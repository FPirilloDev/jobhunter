<!--
  PLANTILLA README — adaptable. Sumá features/secciones sin romper la estructura.
  Los marcadores <!-- ADD:* --> indican dónde crece cada parte.
  Idioma: español. Versión en inglés: README.md
-->

# 🎯 JobHunter v2

**Un motor autónomo de búsqueda de empleo remoto.** Cada 2 días junta ofertas de
5 APIs públicas de empleo, las filtra en Python a costo casi nulo, las clasifica con
IA (modelo barato para el triage, mejor modelo para los finalistas) y, por cada
puesto que vale la pena, escribe una carta de presentación y adapta un CV — después
te manda todo listo por mail. Vos solo hacés clic y postulás.

> 🇬🇧 English version → [README.md](README.md)

<!-- ADD:badges -->
`Python 3` · `Anthropic Claude (Haiku + Sonnet)` · `python-docx` · `SMTP / Gmail` ·
`Windows Task Scheduler` · `APIs REST/JSON`

---

## Por qué existe

Buscar trabajo es repetitivo: revisar varias bolsas, descartar lo presencial /
mal pago / de jornada completa, y para cada oferta buena reescribir una carta y
ajustar el CV con las palabras clave del aviso. JobHunter hace todo eso solo y solo
te interrumpe con un mail cuando hay algo que vale la pena. **Nunca postula por vos —
"yo busco, vos aplicás".**

## Lo destacado

- **Diseño de dos motores.** Un **motor de búsqueda** en Python, determinista, corre
  solo; un **panel de control** conversacional aparte es donde el usuario ajusta
  keywords, historia y configuración. El panel nunca busca; el motor no toca la
  config más allá de pausar/reanudar.
- **Pipeline de IA consciente del costo.** Un **prefiltro** barato en Python
  (dedupe, filtros duros, score por keywords) baja ~300 ofertas crudas a ~60 *antes
  de gastar un solo token*. Después **Haiku** clasifica en lotes y **Sonnet** solo
  redacta para los ~5 finalistas. Con prompt caching y **topes** por corrida y
  mensuales, queda en unos pocos dólares al mes.
- **CV adaptado por puesto (ATS).** Reescribe el CV base hacia las keywords de la
  oferta **sin inventar nada**; el CV se identifica por *empresa + rol* (dos roles
  distintos de la misma empresa reciben CVs distintos) y se reutiliza/limpia solo.
- **Confiabilidad por diseño.** Contador único de corridas, escritura atómica del
  estado, lock anti-concurrencia, cadencia autocurable (se pone al día si la PC
  estuvo apagada) y candado anti "mail zombie" para que un mail viejo no se reenvíe.
- **Integraciones defensivas.** 5 APIs de empleo parseadas a la defensiva (si una
  falla, no rompe la corrida); API de Anthropic con reintentos y manejo de 401/400.
- **Corre en silencio en Windows** como tarea programada oculta (`pythonw`), más una
  suite de 13 tests que corre sin red/API/SMTP.

<!-- ADD:destacado -->

## Arquitectura

```
Tarea de Windows (oculta, cada día)
   └─ ¿corresponde correr? (cada 2 días, autocurable) → no → sale en 1s
        └─ trae 5 APIs de empleo  →  ~300 crudas         [0 tokens]
            └─ prefiltro en Python →  ~60 candidatos      [0 tokens]
                └─ triage (Haiku, en lotes)               → ALTA / MEDIA / DESCARTADA
                    └─ finalistas (Sonnet): carta + CV .docx adaptado
                        └─ arma el mail HTML → envía (SMTP) + adjunta CVs
                            └─ limpia CVs viejos · guarda estado · libera lock
```

Más detalle: [`docs/architecture.md`](docs/architecture.md) ·
diagrama de flujo: [`docs/flow.mermaid`](docs/flow.mermaid)

## Stack técnico

Python 3 · API de Anthropic (Claude Haiku 4.5 + Sonnet 5) · `python-docx` ·
`urllib` · `smtplib` (Gmail SMTP) · JSON/CSV/Markdown · plantilla de mail HTML/CSS ·
Windows Task Scheduler · PowerShell · Batch. **Sin base de datos — todo en archivos.**

## Qué hay en este repositorio

Este repo es una **vitrina**: documenta el sistema y muestra piezas representativas,
pero **no** incluye el código fuente completo y ejecutable.

- [`docs/architecture.md`](docs/architecture.md) — arquitectura y flujo
- [`docs/code-snippets.md`](docs/code-snippets.md) — 6 fragmentos de código comentados
- [`docs/example.md`](docs/example.md) — una oferta → reporte → card del mail
- [`docs/mail-template.html`](docs/mail-template.html) — la plantilla HTML del mail
- [`docs/config.example.json`](docs/config.example.json) · [`docs/search.example.json`](docs/search.example.json) — config con secretos tapados

<!-- ADD:docs -->

## Capturas

Mails reales que envía el motor (las cards de oportunidades de una corrida, la
sección de descartadas con las stats, y los CVs adaptados adjuntos).

| Encabezado | Card de oportunidad | Descartadas + stats | CVs adjuntos |
|---|---|---|---|
| ![](docs/screenshots/01-email-header.jpeg) | ![](docs/screenshots/02-opportunity-card.jpeg) | ![](docs/screenshots/03-discarded-and-footer.jpeg) | ![](docs/screenshots/04-attached-cvs.jpeg) |

<!-- ADD:capturas -->

## Estado y roadmap

**En producción** para un perfil (cadencia autocurable de 2 días, topes de gasto,
CVs adaptados, ejecución silenciosa, 13 tests en verde). **Límites conocidos:** el
mercado remoto part-time es angosto (algunas corridas no traen finalistas — es
esperable); no scrapea LinkedIn/Indeed (sus términos lo prohíben), así que esas
quedan a mano. **Próximo:** terminar el segundo perfil, sumar métricas de resultado,
evaluar más fuentes con API abierta.

<!-- ADD:roadmap -->

## Autoría

Este proyecto fue **ideado y dirigido por el autor; el código lo escribió una IA
bajo su dirección.** El autor fue el **director de producto, corrector lógico y QA
en la vida real** — no el programador: definió qué construir y las reglas, detectó
cada bug mirando los mails reales (mails "zombie" repetidos, numeración rota, gasto
invisible, CVs sin adaptar), impulsó la decisión de arquitectura clave (migrar de
un setup frágil a un motor Python controlado con topes de gasto) y mantuvo duras las
reglas de integridad (no inventar experiencia, no auto-postular). La IA implementó
todo el software siguiendo esa dirección.

## Licencia

[MIT](LICENSE) · _Poné como titular tu nombre/usuario de GitHub._
