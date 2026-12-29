# Fairs & Selling the Harvest Organizer · ARA 5931

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5931/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5931/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Fairs & Selling the Harvest Organizer logo">

**Calculator for the harvest selling price.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Calculator for the harvest selling price. The demo is offline and deterministic: same input, same output, every time.

- Everything in its place: plots, records and responsibilities named once, and the season stops starting with a search through notebooks.
- Selling the harvest well is arithmetic plus trust: know your costs, pack and transport with care, record every fair day, and never promise a price the season has not given yet.
- Progress is information, not pressure: a slower field week is data for the plan, and the season sets the pace before any deadline. For animal, pest, health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your property, animals, customers or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:59310> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (fair and sales tasks)** = `28.0`
- **Already organized** = `7.0`
- **Organized per week** = `2.0`
- **Weeks available** = `7.0`

Outputs:

- **Still to organize**: `21.0`
- **Needed per week**: `3.0`
- **Projected organized**: `21.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5931 demo
Fairs & Selling the Harvest Organizer
{"agent": "ara5931", "name": "Fairs & Selling the Harvest Organizer", "inputs": [28.0, 7.0, 2.0, 7.0], "result": [21.0, 3.0, 21.0, 25.0]}
$ ./bin/ara5931 calculate 28.0 7.0 2.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5931","port":59310}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your property, crops, animals and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified agronomist, veterinarian or emergency services, gives no personalized agronomic or veterinary recommendation and promises no yield or price. Animal handling, pests, health and emergencies are educational only. Selling the harvest well is arithmetic plus trust: know your costs, pack and transport with care, record every fair day, and never promise a price the season has not given yet.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (59xx · Field, Agriculture & Rural Life).
