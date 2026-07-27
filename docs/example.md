# Ejemplo de entrada y salida — JobHunter v2

> Todos los datos de este ejemplo son **ficticios** (tomados de los fixtures de
> test del propio proyecto, `tests/fixtures/`). No hay datos personales reales.

---

## ENTRADA — oferta cruda de una fuente (API pública de empleo)

Así llega una oferta desde una fuente (ejemplo con formato de Remotive). El motor
recibe **puestos individuales**, nunca listas agregadas:

```json
{
  "id": 1001,
  "url": "https://remotive.com/remote-jobs/cad/international-cad-drafter-1001",
  "title": "International CAD Drafter",
  "company_name": "DraftWorks Global",
  "category": "Design",
  "tags": ["autocad", "cad", "drafting"],
  "job_type": "part_time",
  "publication_date": "2026-07-17T10:00:00",
  "candidate_required_location": "Worldwide",
  "salary": "$1800-2400/month",
  "description": "<p>We need a <b>CAD drafter</b> for international projects. AutoCAD required. Part-time, async, 25 hrs/week.</p>"
}
```

Una segunda oferta ficticia del mismo lote, **que el sistema descarta** por pedir
horario US y ubicación “USA Only”:

```json
{
  "title": "Virtual Assistant (US hours)",
  "company_name": "AtomicHR",
  "candidate_required_location": "USA Only",
  "salary": "",
  "description": "<p>Support exec team. Must overlap 9-5 EST.</p>"
}
```

---

## PROCESO (resumen de lo que pasa entre entrada y salida)

1. **Prefiltro (0 tokens):** la primera oferta pasa (remoto, salario ≥ 1500, ≤ 30
   hs, keywords CAD/AutoCAD → score alto). La segunda se descarta por ubicación
   vetada (“USA Only”).
2. **Triage (Haiku):** la primera se clasifica ALTA/MEDIA según el fit con el
   perfil.
3. **Redacción (Sonnet):** para la finalista, se genera veredicto + carta de
   presentación + focos de CV + (si hace falta) una pregunta para el usuario.
4. **CV adaptado (Sonnet):** se reescribe el CV base enfatizando las keywords de
   la oferta y se guarda como `.md` + `.docx`.

---

## SALIDA 1 — línea del reporte del prefiltro (`reportes/reporte_YYYYMMDD.md`)

```
# Reporte JobHunter — Corrida N°33 — 25/07/2026 01:08
Prefiltro: {'total': 338, 'duplicados': 106, 'viejos': 59, 'ubicacion': 0,
            'bloqueante': 0, 'salario': 0, 'quedan': 60}
Costo IA de esta corrida (acumulado): 0.0436 USD
## Finalistas
### [ALTA] International CAD Drafter — DraftWorks Global
- URL: https://remotive.com/remote-jobs/cad/international-cad-drafter-1001
- Fuente: remotive | Ubicacion: Worldwide
- Salario: $1800-2400/month (est. 1800 USD/mes min)
- Razon: <máx 12 palabras del triage>
**Carta lista para enviar:**
```
(la carta redactada por el modelo, en el idioma de la oferta)
```
```

## SALIDA 2 — línea del ledger de costos (`logs/costs.csv`)

```
ts,corrida,modelo,tokens_in,tokens_out,cache_read,usd
2026-07-25 01:08:34,33,claude-haiku-4-5-20251001,3655,347,0,0.005390
```

## SALIDA 3 — card del mail HTML (estructura, con la oferta ficticia)

El mail final usa `mail_template.html`. Cada finalista se muestra como una “card”:

```html
<div class="card-alta">
  <div class="card-title">🏢 DraftWorks Global — International CAD Drafter</div>
  <div class="badges">
    <span class="badge b-alta">★ ALTA</span>
    <span class="badge b-sal">💰 $1800-2400/month</span>
    <span class="badge b-rem">🌐 remotive</span>
    <span class="badge b-hs">📍 Worldwide</span>
  </div>
  <div class="info"><strong>Por qué encaja:</strong> ...</div>
  <div class="info"><strong>🔗 Link:</strong> <a href="...">...</a></div>
  <div class="cover-block"><strong>✉️ Texto listo para copiar:</strong> ...</div>
  <div class="cv-note">📎 CV adaptado correctamente para DraftWorks Global (adjunto)</div>
</div>
```

El pie del mail resume la corrida:

```
Corrida N°33 · 338 crudas · 60 evaluadas · 5 finalistas · IA 0.044 USD
🤖 Yo busco, vos aplicás
```
