# Neighborhood Festivals & Traditions Planner · ARA 6086

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6086/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6086/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Neighborhood Festivals & Traditions Planner logo">

**Calendar of street and neighborhood festivals.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Calendar of street and neighborhood festivals. The demo is offline and deterministic: same input, same output, every time.

- Anchor the calendar on fixed dates first, then add the movable feasts around them.
- Confirm dates with organizers each year; tradition is steady, schedules are not.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60860> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Festivals on my calendar** = `24.0`
- **Already scheduled** = `6.0`
- **Scheduled per month** = `2.0`
- **Months ahead** = `6.0`

Outputs:

- **Still to schedule**: `18.0`
- **Needed per month**: `3.0`
- **Projected scheduled**: `18.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara6086 demo
Neighborhood Festivals & Traditions Planner
{"agent": "ara6086", "name": "Neighborhood Festivals & Traditions Planner", "inputs": [24.0, 6.0, 2.0, 6.0], "result": [18.0, 3.0, 18.0, 25.0]}
$ ./bin/ara6086 calculate 24.0 6.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6086","port":60860}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Respect heritage sites, local rules and permits; in a crowd or any emergency, follow local authorities and call the emergency services. Confirm dates with organizers each year; tradition is steady, schedules are not.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
