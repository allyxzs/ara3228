# Jewelry Technique Coach · ARA 3228

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Builds a timed step-by-step session plan for jewelry practice, with rest blocks.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Builds a timed step-by-step session plan for jewelry practice, with rest blocks. The demo is offline and deterministic: same input, same output, every time.

- Short rests protect hands, eyes and judgement better than willpower.
- End each session by writing the first step of the next one.
- Technique grows in repetitions you can count, not hours you guess.
- If a step keeps failing, split it in two before adding speed.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:32280> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Steps in the session** = `8.0`
- **Minutes per step** = `30.0`
- **Rest between steps (min)** = `10.0`
- **Sessions planned** = `3.0`

Outputs:

- **Minutes per session**: `310.0`
- **Total practice hours**: `15.5`
- **Focused work (min/session)**: `240.0`
- **Rest share (%)**: `22.58`

```console
$ ./bin/ara3228 demo
Jewelry Technique Coach
{"agent": "ara3228", "name": "Jewelry Technique Coach", "inputs": [8.0, 30.0, 10.0, 3.0], "result": [310.0, 15.5, 240.0, 22.58]}
$ ./bin/ara3228 calculate 8.0 30.0 10.0 3.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3228","port":32280}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a planning aid, not a substitute for bench experience: yields, waste and prices are your inputs, and real material varies. Check critical figures against a test piece before committing expensive stock. Currency is unitless — use your own.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
