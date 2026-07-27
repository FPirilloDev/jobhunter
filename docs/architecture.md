# Arquitectura — JobHunter v2

> Diagrama y descripción del flujo de datos, extraídos del código real
> (`jobhunter/*.py`). Sin datos personales.

## Dos piezas que NO se mezclan

JobHunter tiene dos programas separados que comparten los mismos archivos en disco
pero nunca corren juntos:

1. **Motor de búsqueda (Python).** Es quien busca. Corre solo, en segundo plano,
   sin ventana (`pythonw -m jobhunter`), disparado por una tarea de Windows cada 2
   días. No hace falta hablar con él.
2. **Panel de control (sesión de asistente de IA conversacional).** Lo abre un
   `.bat` de perfil (ej. `Franco.bat`). Sirve para charlar con el usuario y
   gestionar sus datos (keywords, historia, perfil, pausar/reanudar, revisar
   resultados). NUNCA busca trabajo ni manda mails.

Regla de oro del sistema: **el panel gestiona datos; el motor busca.**

## Flujo de una corrida del motor (ASCII)

```
                    Tarea de Windows "JobHunterV2"
                 (mediodía + al iniciar sesión, oculta)
                                 │
                                 ▼
                        python -m jobhunter
                                 │
                    ┌────────────┴─────────────┐
                    │  cadence.should_run()     │  ¿pasaron >= 2 días desde
                    │  (¿toca correr hoy?)       │   la última corrida OK?
                    └────────────┬─────────────┘
                       no ◄──────┤──────► sí
                    (sale en 1s) │
                                 ▼
                   tomar_lock() (state_v2.lock)  ← evita 2 corridas simultáneas
                                 │
                                 ▼
              config.cargar_perfiles()  → perfiles con busqueda.json activo=true
                                 │
              ┌──────────────────┴────── por cada perfil activo ──────────┐
              ▼                                                            │
   sources.fetch_all()   ← APIs públicas de empleo (0 tokens de IA)        │
   (Remotive, RemoteOK,     Cada puesto llega INDIVIDUAL (no listas)       │
    Jobicy, Arbeitnow,                                                     │
    Himalayas)                                                            │
              │                                                            │
              ▼                                                            │
   sources.prefiltrar()  ← filtro barato en Python ANTES de gastar tokens: │
   dedupe → antigüedad → ubicación vetada → skills bloqueantes →           │
   salario bajo → score por keywords → top 60                              │
              │                                                            │
              ▼                                                            │
   ai.triage()  (Haiku)  ← clasifica en ALTA / MEDIA / DESCARTADA en lotes │
   perfil como bloque system con cache (relee al 10% del precio)           │
              │                                                            │
              ▼   (top 5 finalistas ALTA/MEDIA)                            │
   ai.evaluar_finalista() (Sonnet) ← veredicto + carta de presentación +   │
                                     focos de CV + pregunta_franco          │
              │                                                            │
              ▼                                                            │
   ai.adaptar_cv() (Sonnet) → cv.guardar_cv_adaptado() → .md + .docx        │
   (reordena y enfatiza; PROHIBIDO inventar)                                │
              │                                                            │
              ▼                                                            │
   report.escribir_reporte()  → reportes/reporte_YYYYMMDD.md                │
   report.render_mail()       → HTML con mail_template.html                 │
              │                                                            │
              ▼                                                            │
   mailer.enviar()  → SMTP Gmail → mail_postulaciones.txt del perfil        │
   (o .eml en logs/outbox/ si es --dry-run)                                 │
              │                                                            │
              └──────────────► costs.Ledger → logs/costs.csv (gasto por corrida)
                                 │
                                 ▼
              state.save_state()  → contador de corrida +1, última OK, pausa
                                 │
                                 ▼
                          soltar_lock()
```

## Guardas de dinero y de errores

- **Topes de gasto**: `costs.Ledger.check()` corre ANTES de cada llamada a la API.
  Tope por corrida (1.50 USD) y tope mensual (10 USD). Si se alcanza, corta.
- **Anti "mail zombie"**: el `mailer` recibe el HTML generado EN memoria en esa
  corrida; nunca relee un resumen viejo del disco. Si la corrida no generó
  contenido, el mailer ni se invoca.
- **Contador único**: el número de corrida vive solo en `state_v2.json` (reemplazó
  los "markers" del sistema viejo que causaban saltos y duplicados).
- **Autocuración de cadencia**: si la PC estuvo apagada, la corrida se pone al día
  al próximo encendido, sin números fantasma.
- **Fuentes a prueba de fallos**: si una API cambia de formato o cae, se anula ELLA
  sola; jamás tira la corrida entera.

## Flujo del panel de control (aparte del motor)

```
Franco.bat → abre sesión de asistente IA conversacional
   └─ carga config/panel_control.md + archivos del perfil activo
       └─ repaso inicial (estado del motor, consultas pendientes)
           └─ el usuario pide cambios → se editan busqueda.json / historia.md /
              perfil.md, se pausa/reanuda el motor, se resuelven consultas
```

El motor deja preguntas puntuales en `consultas_pendientes.md`; el panel las
levanta y se las plantea al usuario en la charla siguiente. El motor NO lee ese
archivo (no ensucia el contexto de matching).
