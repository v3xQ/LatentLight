![LatentLight](docs/latent_light_dark_header.png)

# LatentLight

See what your inference engine is doing — in color.

LatentLight drives every OpenRGB-visible device to a color reflecting the
live state of a local LLM inference engine (Strata, basalt-ada, or anything
speaking the same `/metrics` dialect):

| Engine state              | Color         |
|---------------------------|---------------|
| reading the prompt        | blue          |
| thinking                  | yellow        |
| answering                 | green         |
| idle                      | red           |
| engine unreachable (down) | dark (black)  |

## Known engine combinations (probe-verified live, 2026-12-12)

| `live.state` | `live.phase`         | Color  |
|--------------|----------------------|--------|
| `idle`       | `null`               | red    |
| `reading`    | `reading the prompt` | blue   |
| `generating` | `thinking`           | yellow |
| `generating` | `answering`/`null`   | green  |

Engine unreachable (`/metrics` not answering — engine down or restarting):
the `down` state maps to RGB(0, 0, 0) — lights dark. Black is off on
virtually all devices; a few firmwares keep a minimum glow.

Any transition logs the raw pair (`state=... raw live.state=... live.phase=...`)
so unmapped combinations are visible in `latentlight.log` for rule tuning.

## Layout

- `latent_light/config.py` — YAML config, engine profiles, validated defaults
- `latent_light/status.py` — poll + classify
- `latent_light/lights.py` — OpenRGB SDK wrapper (per-device failures isolated, auto-reconnect)
- `latent_light/daemon.py` — main loop, CLI, logging
- `mock/mock_metrics_server.py` — cycles live.state idle→reading→thinking→answering; `--engine basalt|strata` payload dialects
- `tests/` — unit + end-to-end (mock metrics server, stubbed OpenRGB)

## Quick start

1. OpenRGB installed and running with the SDK server enabled
   (**Settings → General → Server**, port 6742).
2. Copy this repo somewhere permanent (e.g. `C:\\LatentLight`), then:
   ```
   cd C:\\LatentLight
   python -m venv venv
   venv\\Scripts\\pip install -r requirements.txt
   ```
3. Smoke test without touching hardware:
   `venv\\Scripts\\python -m latent_light --dry-run --once`
4. One live poll: `venv\\Scripts\\python -m latent_light --once` — watch the
   `first payload: live.state=...` log line; if a state shows as
   `unrecognized ... -> fallback`, tune `phase_rules` in `config.yaml`.
5. Run for real (console-free on Windows): `venv\\Scripts\\pythonw -m latent_light`

No `config.yaml` needed — the built-in defaults already target a local
engine on the same machine with the `basalt` profile. Copy
`config.example.yaml` to `config.yaml` only to tune (or switch
`engine: strata`).

## Run at logon (Windows Task Scheduler)

OpenRGB talks to USB/HID devices, so the task must run in the logged-in
user's interactive session — not as LocalSystem. PowerShell (as the user):

```powershell
$action = New-ScheduledTaskAction -Execute "C:\\LatentLight\\venv\\Scripts\\pythonw.exe" \`
    -Argument "-m latent_light" -WorkingDirectory "C:\\LatentLight"
$trigger = New-ScheduledTaskTrigger -AtLogOn
Register-ScheduledTask -TaskName "LatentLight" -Action $action -Trigger $trigger \`
    -Description "LatentLight status lights for the local inference engine" -Force
```

`-WorkingDirectory` matters: the `latent_light` package is imported from the
repo directory and `latentlight.log` is written there. Start now with
`Start-ScheduledTask -TaskName "LatentLight"`; remove with
`Unregister-ScheduledTask -TaskName "LatentLight" -Confirm:$false`.

On Linux, run under your user session (e.g. a systemd user unit, or
`nohup venv/bin/python -m latent_light &`).

## Configuration

Precedence: CLI flags / env vars > `config.yaml` > engine-profile defaults >
built-in defaults.

CLI: `--config --engine --status-url --interval --openrgb-host --openrgb-port
--log-file --log-level --dry-run --once`

Env: `LATENTLIGHT_CONFIG`, `LATENTLIGHT_ENGINE`, `LATENTLIGHT_STATUS_URL`,
`LATENTLIGHT_POLL_INTERVAL`, `OPENRGB_HOST`, `OPENRGB_PORT`.

## Tests

```
python -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m unittest tests.test_status -v
.venv/bin/python tests/test_e2e.py
```

## Credits

This project unifies and extends status lighting for local LLM inference engines,
combining and improving upon several foundational open-source projects:

### Core Building Blocks

- **[OpenRGB](https://github.com/calcprogrammer1/openrgb)** — The reference OpenRGB SDK
  for device control. LatentLight uses OpenRGB's Python SDK to map inferred
  states to RGB lighting.

- **[Basalt](https://github.com/jesdga95/basalt)** — The original basalt-ada daemon
  that exposed `/metrics` endpoints for inference engine state. LatentLight
  adapted its metrics vocabulary and structure.

- **[Basalt-Ada](https://github.com/KurrynDev13/Basalt-Ada)** — Enhanced basalt with
  additional engine profiles and refined metrics formatting. Verified identical
  metrics dialect to original basalt.

- **[StrataRGB](https://github.com/niko1221/strata)** — The StrataRGB daemon that
  provided alternative engine profiles and refined state detection. Merged
  profiles from both StrataRGB and basalt-ada into a unified daemon.

### Merged & Extended

This project merges StrataRGB and BasaltRGB (both authored by v3xQ, MIT license)
into one daemon with engine profiles. basalt-ada's `/metrics` vocabulary was
verified identical to Strata's by live probe on 2026-12-12. Additional
enhancements include:

- Unified daemon architecture supporting multiple engine profiles
- Improved OpenRGB SDK wrapper with auto-reconnect and per-device failure isolation
- Comprehensive test suite with mock metrics server and stubbed OpenRGB
- Windows Task Scheduler integration for logon startup
- Linux systemd user unit support

All original projects remain MIT-licensed and are independent; this project
builds on top of them without claiming ownership.
