# Architecture

> **Scope.** This document describes the deployment's process topology,
> contract boundaries, lifecycle, execution semantics, and failure modes. It
> does not restate per-tool arguments or algorithms; those live in the package
> READMEs. Wire framing is in
> [PLC_PROTOCOL.md](PLC_PROTOCOL.md).

## 1. Design constraints

The deployment is deliberately small and deterministic:

- Robonix sends validated waypoints; it never executes model-generated code.
- Only one package owns the PLC socket. No skill knows the PLC address, frame
  format, CRC, or ACK encoding.
- Geometry is a pure function of the request. A request either produces a
  fully validated plan or no motion at all.
- The machine has no perception and no real-time feedback; correctness comes
  from planning-time validation and PLC ACKs, not closed-loop control.

## 2. Process topology

```text
Pilot / LLM
    │ MCP tool calls
    ├───────────────────────────┐
    ▼                           ▼
skill-write_text-rbnx       skill-draw-rbnx
robonix/skill/write_text/*  robonix/skill/draw/*
text → strokes → waypoints  scene / raster / prompt → waypoints
    │                           │
    └─────────────┬─────────────┘
                  │ gRPC: move (point-by-point), home
                  ▼
primitive-hdu-cass-plc
robonix/primitive/hdu_cass_plc/*
lifecycle · serial PLC session · workspace guard · status synthesis
                  │ TCP: framed binary commands
                  ▼
external PLC (MatrixBox MX4001)
motion interpolation · limits · emergency stop
```

System services (`atlas`, `executor`, `soma`, `pilot`, `liaison`) are provided
by the Robonix CLI and started by `rbnx boot` before user packages. Atlas is
the discovery plane; Executor activates skills on their first MCP call.

## 3. Contract surface

### Primitive

| Contract | Mode | Transport |
| --- | --- | --- |
| `robonix/primitive/hdu_cass_plc/get_state` | rpc | gRPC + MCP `get_state` |
| `robonix/primitive/hdu_cass_plc/move` | rpc | gRPC + MCP `move` |
| `robonix/primitive/hdu_cass_plc/home` | rpc | gRPC + MCP `home` |
| `robonix/primitive/hdu_cass_plc/power_on` | rpc | MCP `power_on` only |
| `robonix/primitive/hdu_cass_plc/power_off` | rpc | MCP `power_off` only |

### Skills

| Contract | Provider | Mode |
| --- | --- | --- |
| `robonix/skill/write_text/write` | write_text | rpc + MCP |
| `robonix/skill/draw/config` | draw | rpc + MCP |
| `robonix/skill/draw/scene` | draw | rpc + MCP |
| `robonix/skill/draw/prompt` | draw | rpc + MCP |
| `robonix/skill/draw/render_preview` | draw | rpc + MCP |
| `robonix/skill/draw/image` | draw | rpc + MCP |
| `robonix/skill/draw/list_images` | draw | rpc + MCP |

The shared lifecycle `robonix/lifecycle/driver` is registered automatically by
the framework for every package; it is not listed in package manifests. The
skills consume only `move` and `home` (resolved on activation) and read
drawable area / pen heights from `config/plotter.yaml`. `power_on`,
`power_off`, `get_state`, `move`, and `home` are also exposed directly to
Pilot/LLM so power, homing, and diagnostics are not hidden behind a skill.

## 4. Package boundaries

### Why there is no service layer

A service layer would add an Atlas lookup and a process hop without adding
semantics: there is no perception, planning, or multi-device coordination.
Text-to-waypoints and raster-to-waypoints are pure conversions and belong in
skills. If perception is added later, it can be introduced as a service and
discovered through Atlas without changing the primitive contract.

### Why text and drawing are separate skills

| | Text | Drawing |
| --- | --- | --- |
| Input | String | JSON scene, raster file, or prompt |
| Configuration | Font size, spacing, origin | Directories, renderer, tracing, imagegen |
| File I/O | None | Controlled `image_dir` / `output_dir` |
| Typical failures | Missing glyphs, layout overflow | Path escape, invalid scene, blank image |

Separate packages keep each `config.spec` and MCP description small and
prevent fields such as `font_size_mm` from leaking into the drawing surface.

### Why the primitive is declared first

`rbnx boot` starts packages in manifest order and performs no retry of the
whole stack. Skills resolve `move` and `home` when they are first activated,
so the primitive must already be registered in Atlas. Declaring the primitive
first avoids the activation retry delay.

## 5. Runtime lifecycle

### Primitive

- `CMD_INIT`: parse `config/workcell.yaml` and validate transport tuning; no
  PLC connection is made. The first request opens the single PLC session.
- `CMD_ACTIVATE` / `CMD_DEACTIVATE`: primitive stays available; no automatic
  reconnect after channel loss (poisoned target, `transport_error=1`).
- `CMD_SHUTDOWN`: `POWER_OFF` on healthy sessions when `shutdown_power_off`
  is true, then the `0x0A` close handshake.

### Skills

- `CMD_INIT`: parse config and validate directories. No upstream discovery
  and no PLC connection.
- `CMD_ACTIVATE`: triggered by Executor on the first MCP call. Resolve
  `move` and `home` through Atlas, then read `config/plotter.yaml` once.
  Missing endpoints return `Deferred`; the next MCP call retries.
- Tool calls are synchronous: they return only after the primitive responds
  or the configured timeout expires.

Details per package:
[primitive](https://github.com/syswonder/primitive-hdu-cass-plc-rbnx),
[write_text](https://github.com/syswonder/skill-write_text-rbnx),
[draw](https://github.com/syswonder/skill-draw-rbnx).

## 6. Data flow

All motion paths share the same contract:

```text
request
  → validate config, paths, and input domain
  → build waypoints
  → validate workspace, pen heights, and point budget
  → [HOME before motion]
  → [debug preview, drawing only]
  → move: one MCS move per point (each blocks until PLC ACK)
  → [auto_home after success]
  → response with plan summary or explicit failure
```

Geometry (drawable area, pen heights) is read once on activation from
`config/plotter.yaml`; `get_state` is diagnostic only and is never used as a
geometry source.

Tool-specific transformations:

| Tool | Transformation | Motion |
| --- | --- | --- |
| `write` (`robonix/skill/write_text/write`) | Text → vendored single-stroke glyphs → scaled, spaced, wrapped polylines | Yes, unless `dry_run` |
| `scene` | JSON scene → analytic polylines; no rasterisation | Yes, unless `dry_run` |
| `render_preview` | JSON scene → supersampled monochrome PNG with orientation metadata | No |
| `prompt` | Prompt → external image service → PNG → trace → polylines | Yes, unless `dry_run` |
| `image` | Raster → threshold/edge extraction → trace → polylines | Yes, unless `dry_run` |
| `list_images` | Enumerate allowed files under the read roots | No |
| `config` | Return runtime policy flags | No |
| `hdu_cass_plc/home` | PLC homing routine to its configured zero | Yes |
| `hdu_cass_plc/power_on` | Power on and enable the axis group | No |
| `hdu_cass_plc/power_off` | Power off and disable the axis group | No |
| `hdu_cass_plc/get_state` | Read position/status (diagnostic) | No |

`dry_run` performs every validation and planning step but sends no move
sequence and never homes or previews. `prompt` with `dry_run=true`
still generates and writes its PNG, because image generation precedes
planning. `render_preview`, `list_images`, and `config` are
side-effect-free with respect to motion.

The `prompt` failure path is a planner decision, not an automatic
fallback: the tool returns `success=false`, and Pilot may author a simple
declarative scene and call `scene` next.

## 7. Execution semantics

The primitive implements a synchronous, one-command-at-a-time model:

1. Requests to the same `host:port` are serialized inside the process; a
   caller that cannot acquire the session within `queue_timeout_s` receives
   `transport_error=5` (busy).
2. `move` validates the target (workspace box for MCS, non-zero target,
   whitelist) before sending; rejects return `transport_error` 6/7/12 without
   sending a frame.
3. Each `move` sends one framed move command and blocks until the matching
   ACK. The PLC ACKs after motion completion, so each point blocks.
4. On any ACK failure or timeout, the call returns `success=false`. Motion
   commands are never retried automatically; retrying could duplicate a
   pen-down stroke. Channel failures poison the target
   (`transport_error=1`); recovery requires `rbnx shutdown`, PLC
   power-cycle, and `rbnx boot`.

The wire-level meaning of ACKs, timeouts, and `CLOSE` is defined in
[PLC_PROTOCOL.md](PLC_PROTOCOL.md).

Drawing tools apply the capability policies in the draw skill's
[`config.spec`](https://github.com/syswonder/skill-draw-rbnx) before entering
this execution model. Their order is HOME, then the debug preview, then the
move sequence. A failed HOME aborts before motion; a preview failure is
non-fatal.

## 8. Codegen and contract mirroring

Skills need gRPC stubs for the consumed primitive contracts (`Move` and
`Home`; `GetState` is mirrored for completeness), but those contracts are
owned by the primitive. Each skill keeps a read-only mirror:

```text
skill-*/capabilities/
├── <own>.v1.toml                     # provided, listed in package_manifest.yaml
├── lib/...                           # own IDL
├── lib/hdu_cass_plc/srv/...          # identical to the primitive IDL
└── primitive/hdu_cass_plc/*.v1.toml  # mirrored, consume-only contracts
```

Mirrored contracts are **not** listed under `capabilities` in
`package_manifest.yaml`. Atlas therefore does not treat the skill as a
provider; the mirrors exist only so `rbnx codegen --mcp` emits client stubs.

## 9. Runtime environment

This deployment repository contains no Python environment or shared
dependencies. The manifest references the primitive and both skills by `url:`;
`rbnx build -f robonix_manifest.yaml` clones each repository into
`rbnx-boot/cache/<repo-name>/` and runs its `scripts/build.sh`.

Each package repository owns its `pyproject.toml` and a package-local `.venv`.
Its `scripts/build.sh` creates/reuses that `.venv`, installs the package and its
pinned dependencies (including `grpcio`, `protobuf`, `mcp`, `fastmcp`, and
`pyyaml`, plus `numpy`/`Pillow` for draw) along with `robonix-api` from
`rbnx path robonix-api`, and runs `rbnx codegen` with that interpreter. Its
`scripts/start.sh` runs the package module with the package-local `.venv` and
puts the generated `rbnx-build/codegen` directories on `PYTHONPATH`.

Skills read robot geometry from the deployment repository's
`config/plotter.yaml`; the primitive reads its target and workspace box from
`config/workcell.yaml`. Both resolve the deployment root by walking up to a
directory containing `robonix_manifest*.yaml` (the url cache location
`<deploy>/rbnx-boot/cache/<repo-name>` is inside that tree), with
`RBNX_INVOCATION_CWD` / `ROBONIX_WORKSPACE` / package-root fallbacks for
standalone use.

## 10. Failure modes

| Condition | Behavior |
| --- | --- |
| PLC unreachable at first request | Request fails (`transport_error=1`); primitive stays up unless the session was poisoned |
| PLC drops mid-job | Current job fails; target is poisoned (`transport_error=1`); recover with `rbnx shutdown`, PLC power-cycle, `rbnx boot` |
| ACK timeout | Job fails with completed-point count; `transport_error=3` records the cause |
| HOME fails before a draw | Job aborts with `success=false`; no trajectory is sent |
| Preview render fails (`debug: true`) | Warning in `message`; drawing continues |
| Workspace or pen-height violation | Skill rejects the plan; no motion |
| Path outside `image_dir` / `output_dir` | `image` / `list_images` reject before reading |
| Invalid or oversized JSON scene | `scene` / `render_preview` reject the whole request |
| Raster produces no drawable strokes | `image` fails with a hint to change `trace` or `invert` |
| Image generation unavailable or invalid | `prompt` returns `success=false`; generated files, if any, remain in `output_dir` |
| Plan exceeds `max_points` | Rejected during planning; no partial trajectory |
| Concurrent job | Second job receives a busy error; nothing is queued |
| Emergency stop or mid-job failure | No software abort; the pen remains where it stopped and must be homed before retry |
| Missing package `.venv` or codegen output | `scripts/start.sh` exits with an instruction to run `scripts/build.sh` first |
