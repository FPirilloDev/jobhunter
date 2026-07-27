<!--
  README TEMPLATE — adaptable. Añadí features/secciones sin romper la estructura.
  Marcadores <!-- ADD:* --> señalan dónde crece cada parte.
  Idioma: inglés (principal). Versión en español: README.es.md
-->

# 🎯 JobHunter v2

**An autonomous remote-job hunting engine.** Every 2 days it pulls listings from
5 public job APIs, filters them in Python for near-zero cost, ranks them with AI
(cheap model for triage, better model for the finalists), and for each worthwhile
role it writes a cover letter and tailors a CV — then emails everything ready to
apply. You just click and send.

> 🇦🇷 Versión en español → [README.es.md](README.es.md)

<!-- ADD:badges -->
`Python 3` · `Anthropic Claude (Haiku + Sonnet)` · `python-docx` · `SMTP / Gmail` ·
`Windows Task Scheduler` · `REST/JSON APIs`

---

## Why it exists

Job hunting is repetitive: check several boards, discard on-site / underpaid /
full-time roles, and for each good one rewrite a cover letter and tune the CV with
the posting's keywords. JobHunter does all of that unattended and only interrupts
you with an email when something is worth your time. **It never applies for you —
"I search, you apply."**

## Highlights

- **Two-engine design.** A deterministic Python **search engine** runs on a
  schedule; a separate conversational **control panel** is where the user tweaks
  keywords, history and settings. The panel never searches; the engine never
  touches settings beyond pause/resume.
- **Cost-conscious AI pipeline.** A cheap Python **prefilter** (dedupe, hard
  filters, keyword scoring) drops ~300 raw listings to ~60 *before spending a
  single token*. Then **Haiku** triages in batches and **Sonnet** only writes for
  the ~5 finalists. Prompt caching + per-run and monthly **spend caps** keep it at
  a few dollars a month.
- **Tailored CV per posting (ATS-friendly).** Rewrites the base CV toward each
  role's keywords **without inventing anything**; a CV is keyed by *company + role*
  (two different roles at the same company get different CVs) and reused/cleaned
  automatically.
- **Reliability by design.** Single run-counter, atomic state writes, run lock,
  self-healing cadence (catches up if the PC was off), and an anti-"zombie-email"
  guard so a stale email can never be re-sent.
- **Defensive integrations.** 5 job APIs parsed defensively (one failing source
  never breaks a run); Anthropic API with retries and 401/400 handling.
- **Runs silently on Windows** as a hidden scheduled task (`pythonw`), plus a
  13-test suite that runs with no network/API/SMTP.

<!-- ADD:highlights -->

## Architecture

```
Windows Task Scheduler (hidden, every day)
   └─ should_run? (every 2 days, self-healing) → no → exits in 1s
        └─ fetch 5 job APIs  →  ~300 raw          [0 tokens]
            └─ Python prefilter →  ~60 candidates  [0 tokens]
                └─ triage (Haiku, batched)         → ALTA / MEDIA / DESCARTADA
                    └─ finalists (Sonnet): cover letter + tailored .docx CV
                        └─ build HTML email → send (SMTP) + attach CVs
                            └─ clean old CVs · update state · release lock
```

More detail: [`docs/architecture.md`](docs/architecture.md) ·
flow diagram: [`docs/flow.mermaid`](docs/flow.mermaid)

## Tech stack

Python 3 · Anthropic API (Claude Haiku 4.5 + Sonnet 5) · `python-docx` ·
`urllib` · `smtplib` (Gmail SMTP) · JSON/CSV/Markdown · HTML/CSS email templating ·
Windows Task Scheduler · PowerShell · Batch. **No database — everything is files.**

## What's in this repository

This repo is a **showcase**: it documents the system and shows representative
pieces, but it does **not** include the full runnable source.

- [`docs/architecture.md`](docs/architecture.md) — architecture & run flow
- [`docs/code-snippets.md`](docs/code-snippets.md) — 6 annotated code fragments
- [`docs/example.md`](docs/example.md) — a job listing → report → email card
- [`docs/mail-template.html`](docs/mail-template.html) — the HTML email template
- [`docs/config.example.json`](docs/config.example.json) · [`docs/search.example.json`](docs/search.example.json) — config with secrets redacted

<!-- ADD:docs -->

## Screenshots

Real emails delivered by the engine (a run's opportunity cards, the "discarded"
section with run stats, and the tailored CVs attached).

| Email header | Opportunity card | Discarded + stats | Attached CVs |
|---|---|---|---|
| ![](docs/screenshots/01-email-header.jpeg) | ![](docs/screenshots/02-opportunity-card.jpeg) | ![](docs/screenshots/03-discarded-and-footer.jpeg) | ![](docs/screenshots/04-attached-cvs.jpeg) |

<!-- ADD:screenshots -->

## Status & roadmap

**Working in production** for one profile (self-healing 2-day cadence, spend caps,
tailored CVs, silent execution, 13 passing tests). **Known limits:** the part-time
remote market is thin (some runs return no finalists — expected); doesn't scrape
LinkedIn/Indeed (their terms forbid it), so those stay manual. **Next:** finish the
second profile, add result metrics, evaluate more open-API sources.

<!-- ADD:roadmap -->

## Authorship

This project was **conceived and directed by the author; the code was written by
AI under that direction.** The author was the **product owner, logic corrector and
real-world QA** — not the programmer: he defined what to build and the rules,
found every bug by watching the real emails (repeated "zombie" emails, broken run
numbering, invisible spend, un-tailored CVs), drove the key architectural decision
(moving from a fragile agent setup to a controlled Python engine with spend caps),
and kept the integrity rules hard (never invent experience, never auto-apply). The
AI implemented all of the software from that direction.

## License

[MIT](LICENSE) · _Set the copyright holder to your name/GitHub handle._
