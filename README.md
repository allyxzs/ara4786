# Performance Art Organizer · ARA 4786

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4786/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4786/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Performance Art Organizer logo">

**performance art organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

performance art organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything on its hook: label props, costumes and cue sheets once, and setup stops eating the first half hour of rehearsal.
- Performance art is a clear rule lived in public: state the score, set consent and exit lines, and document without turning the audience into material.
- Progress is information, not pressure: a slower rehearsal week is data for the plan, and rest and warm-up come before speed to the premiere.
- Everything stays on this device: export a local JSON backup you control; nothing about your productions or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:47860> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (performances)** = `50.0`
- **Already organized** = `12.5`
- **Organized per week** = `2.0`
- **Weeks available** = `8.0`

Outputs:

- **Still to organize**: `37.5`
- **Needed per week**: `4.69`
- **Projected organized**: `28.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4786 demo
Performance Art Organizer
{"agent": "ara4786", "name": "Performance Art Organizer", "inputs": [50.0, 12.5, 2.0, 8.0], "result": [37.5, 4.69, 28.5, 25.0]}
$ ./bin/ara4786 calculate 50.0 12.5 2.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4786","port":47860}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your stage data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Protected plays and texts appear only as short excerpts with credit; check performance rights before staging any work that is not yours. Performance art is a clear rule lived in public: state the score, set consent and exit lines, and document without turning the audience into material.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (47xx · Theatre, Stage & Performance).
