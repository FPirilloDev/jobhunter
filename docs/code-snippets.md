# Fragmentos de código representativos — JobHunter v2

> Seis fragmentos extraídos textualmente del código real (`jobhunter/*.py`), cada
> uno con una línea de qué hace y por qué importa. Sin datos personales ni secretos.

---

## 1. Prefiltro barato en Python — filtra ANTES de gastar un solo token

*Baja de cientos de ofertas crudas a ≤ 60 candidatos con reglas deterministas
(dedupe, antigüedad, ubicación vetada, skills bloqueantes, salario, score por
keywords). Es la pieza que hace que el gasto de IA sea mínimo.* — `sources.py`

```python
def prefiltrar(jobs, criterios, cfg, log):
    """Filtro barato en Python ANTES de gastar un solo token.
    dedupe -> antiguedad -> ubicacion vetada -> bloqueantes en titulo
    -> salario publicado por debajo del minimo -> score por keywords.
    """
    minimo = float(criterios.get("salario_minimo_usd_mes", 0))
    bloqueantes = [b.lower() for b in criterios.get("skills_bloqueantes", [])]
    kws = [k.lower() for k in criterios.get("keywords", [])]
    ...
    for j in jobs:
        j.empresa = limpiar_empresa(j.empresa, j.url)  # nunca 'name' ni basura
        k = j.clave()
        if k in vistos:            stats["duplicados"] += 1; continue
        if j.fecha_pub and j.fecha_pub < limite_fecha:  stats["viejos"] += 1; continue
        if any(b in ubi for b in ubi_block):  stats["ubicacion"] += 1; continue
        if any(b in tit for b in bloqueantes): stats["bloqueante"] += 1; continue
        j.salario_min_mes_usd = parse_salario_mensual_usd(j.salario_txt)
        if minimo and j.salario_min_mes_usd and j.salario_min_mes_usd < minimo * 0.85:
            stats["salario"] += 1; continue
        j.score = sum(3.0 if kw in tit else (1.0 if kw in texto else 0.0) for kw in kws)
        salida.append(j)
```

---

## 2. Contabilidad de gasto con topes duros — guarda ANTES de cada llamada

*Cada llamada a la API se anota en `logs/costs.csv`; los topes por corrida y
mensual se verifican antes de gastar. Precios por millón de tokens versionados
con fecha (contempla la suba de Sonnet del 01/09/2026).* — `costs.py`

```python
def precio_mtok(model, d=None):
    d = d or date.today()
    m = (model or "").lower()
    if "haiku" in m:               return (1.0, 5.0)
    if "sonnet-5" in m or m == "claude-sonnet-5":
        if d < date(2026, 9, 1):   return (2.0, 10.0)   # precio intro
        return (3.0, 15.0)
    if "sonnet" in m:              return (3.0, 15.0)
    return (5.0, 25.0)  # desconocido: asumir caro (conservador)

class Ledger:
    def check(self):
        """Lanza RuntimeError si un tope esta agotado. Llamar ANTES de cada request."""
        if self.gastado_corrida >= self.tope_corrida:
            raise RuntimeError("Tope por corrida alcanzado (%.2f USD). Corto aca." % self.tope_corrida)
        if self.gastado_mes() >= self.tope_mensual:
            raise RuntimeError("Tope MENSUAL alcanzado. No llamo mas a la API este mes.")
```

---

## 3. Cadencia autocurable, sin markers — “cada 2 días” aunque la PC esté apagada

*Decide si toca correr comparando la fecha de la última corrida OK. Si la máquina
estuvo apagada, se pone al día al próximo encendido; la pausa gana incluso a
`--force`.* — `cadence.py`

```python
def should_run(state, hoy, cadencia_dias=2, force=False):
    if state.get("pausado"):
        return False, "busqueda EN PAUSA (reanudar con: python -m jobhunter --reanudar)"
    if force:              return True, "forzada con --force"
    ult = state.get("ultima_corrida_ok")
    if not ult:            return True, "primera corrida del sistema v2"
    dias = (hoy - date.fromisoformat(str(ult)[:10])).days
    if dias >= cadencia_dias:
        return True, "pasaron %d dia(s) desde la ultima corrida OK" % dias
    return False, "ultima corrida OK hace %d dia(s); faltan %d" % (dias, cadencia_dias - dias)
```

---

## 4. Triage con Haiku — perfil cacheado + salida JSON estricta

*Clasifica las ofertas en ALTA/MEDIA/DESCARTADA en lotes. El perfil va como bloque
`system` con `cache_control`: dentro de una misma corrida los lotes releen el
perfil al 10% del precio. El modelo responde SOLO un array JSON.* — `ai.py`

```python
def _llamar(self, model, system, user, max_tokens):
    self.ledger.check()
    kwargs = dict(
        model=model, max_tokens=max_tokens,
        system=[{"type": "text", "text": system,
                 "cache_control": {"type": "ephemeral"}}],   # cache del perfil
        messages=[{"role": "user", "content": user}],
    )
    if model not in self._sin_temp:
        kwargs["temperature"] = 0
    r = self.client.messages.create(**kwargs)
    cache_read = getattr(r.usage, "cache_read_input_tokens", 0) or 0
    self.ledger.log(model, r.usage.input_tokens, r.usage.output_tokens, cache_read)
    return "".join(b.text for b in r.content if getattr(b, "type", "") == "text")
```

---

## 5. Regla anti-invención en la adaptación de CV

*El prompt de adaptación de CV es explícito: prohíbe inventar experiencia,
empleadores, fechas, títulos o herramientas. Solo reordena, reformula y enfatiza
con las keywords de la oferta, usando como única verdad el CV y el contexto real
del candidato.* — `ai.py`

```python
system = (
    "Adaptas CVs en Markdown para pasar filtros ATS. Reglas duras:\n"
    "1) PROHIBIDO inventar experiencia, empleadores, fechas, titulos o herramientas.\n"
    "2) Fuentes de VERDAD permitidas: el CV original y el CONTEXTO del candidato.\n"
    "3) Reordenas, reformulas y enfatizas con las keywords dadas.\n"
    "4) Mantenes el formato Markdown y el idioma del CV original.\n"
    "5) Respondes SOLO el Markdown del CV final, sin comentarios."
)
```

---

## 6. Candado contra corridas simultáneas (la causa de los números duplicados)

*Un lockfile con PID y antigüedad evita dos corridas a la vez; si el lock quedó
huérfano (>2 h) se pisa. Fue la solución al bug del sistema viejo que duplicaba el
número de corrida.* — `main.py`

```python
def tomar_lock(log):
    """Evita dos corridas simultaneas (la causa de tus numeros duplicados)."""
    if LOCK.exists():
        edad_h = (time.time() - LOCK.stat().st_mtime) / 3600.0
        if edad_h < 2:
            log("Ya hay una corrida en curso (lock de hace %.1f h). Salgo." % edad_h)
            return False
        log("Lock viejo (%.1f h): lo piso, la corrida anterior murio." % edad_h)
    LOCK.write_text(str(os.getpid()), encoding="utf-8")
    return True
```
