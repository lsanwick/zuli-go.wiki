# Zuli Smartplug BLE Protocol

Reverse-engineered from probe sessions on 2026-12-08/09 against a single
Zuli Smartplug (serial `ZSP10100A15102640272`, firmware `1.0.9.5
(HW: 0.5, Other: 100)`). The reference implementation in
[`zuli-go`](https://github.com/lsanwick/zuli-go) (`protocol.go`,
`device.go`) matches the device behavior confirmed by these probes.

## Source

This document was migrated verbatim from `docs/protocol.md` in the original
`lsanwick/zuli` repository, where it was written alongside the probing
sessions and tooling:

- **Probing tooling**: `tools/probe_*.py` (Python, [bleak](https://github.com/hbldh/bleak))
  in the `lsanwick/zuli` repository — not vendored into this repo.
- **Raw session evidence**: `probe_results/<timestamp>-<name>/*.jsonl` in
  that repository — append-only JSONL logs of every request/response.
- **Prior art**: [byerlyb20/zuli](https://github.com/byerlyb20/zuli)
  reconstructed the protocol from the Android app; see the end for what was
  cross-checked against it.

## How the probe was performed

Every claim below comes from live experiments against the physical plug:

1. **Scan & connect** — `probe_scan.py` / `probe_gatt.py` scanned for the
   advertised name `Zuli Smartplug`, then connected with bleak and enumerated
   the GATT table (service and characteristic UUIDs, read/write properties).
2. **Command-pipe experiments** — `probe_send.py` writes a raw hex packet to
   the command pipe characteristic (`...ffffff03`), reads the response back,
   and logs both as JSONL. Response = echoed opcode + status byte (see section 3).
3. **Opcode sweep** — `probe_sweep.py` walked opcodes `0x00`–`0x5c+` with
   benign payloads, recording status codes. Destructive commands (factory
   reset `0x02`) are excluded unless explicitly enabled with
   `--include-destructive`; reset additionally requires a magic confirmation
   suffix to fire.
4. **Experiment batteries** — `probe_gaps.py` … `probe_gaps4.py`,
   `probe_deep.py`, `probe_params.py` ran structured follow-up experiments
   (schedule info tail, attribute bytes, schedule-enable, clock round-trips,
   advertising correlation, …) to close gaps found in the sweep.
5. **Real-load verification** — power metering (opcode `0x20`) was verified
   with a 5.3 W LED lamp dimmed at 10/25/50/75/100 %, confirming the payload
   is a real meter and not constants.
6. **Safety** — the plug only advertises while disconnected, so each
   experiment phase reconnects as needed; sessions were always left with the
   plug off and disconnected.

Shared helpers (`probe_common.py`): advertising scan by name, connect,
write-then-read on the command pipe (2 s timeout), and the `SessionLog`
JSONL writer.
