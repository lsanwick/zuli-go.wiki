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

- **Probing tooling**: `probe_*.py` (Python, [bleak](https://github.com/hbldh/bleak))
  — originally in `tools/` in the `lsanwick/zuli` repository, now vendored
  into this repo under [`probe/`](https://github.com/lsanwick/zuli-go/tree/main/probe).
- **Raw session evidence**: `probe_results/<timestamp>-<name>/*.jsonl` —
  append-only JSONL logs of every request/response, vendored in this repo
  under [`probe_results/`](https://github.com/lsanwick/zuli-go/tree/main/probe_results).
- **Prior art**: [byerlyb20/zuli](https://github.com/byerlyb20/zuli)
  reconstructed the protocol from the Android app; see §6 for what was
  cross-checked against it.

## How the probe was performed

Every claim below comes from live experiments against the physical plug:

1. **Scan & connect** — `probe_scan.py` / `probe_gatt.py` scanned for the
   advertised name `Zuli Smartplug`, then connected with bleak and enumerated
   the GATT table (service and characteristic UUIDs, read/write properties).
2. **Command-pipe experiments** — `probe_send.py` writes a raw hex packet to
   the command pipe characteristic (`...ffffff03`), reads the response back,
   and logs both as JSONL. Response = echoed opcode + status byte (see §3).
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

## 1. Discovery & Advertising

- Advertised name: `Zuli Smartplug`, manufacturer ID **405 (0x0195)**.
- Manufacturer data payload: `8cee` + `[brightness]` + `[00]` + `0002`
  - `8cee64000002` while ON @ 100 %, `8cee00000002` while OFF — **byte 2 is
    the current brightness** (0x64 = 100, 0x00 = off).
  - Bytes 3–4 vary between sessions (`09`, `01`, `00`); unknown small counter.
- The device **only advertises while disconnected**. While a BLE connection is
  active it stops advertising entirely (confirmed: 0 advertisement frames in
  every connected scan phase).

## 2. GATT layout

Service `aca2bce-bb13-4e77-8160-18552daf06e1` (all characteristics
read/write):

| UUID suffix | Role |
|---|---|
| `ffffff01` | flags, stable value `070000090505640100020564` |
| `ffffff02` | trigger: write `01` → device drops the connection and reboots its BLE side (recovers in ~1 s, no factory reset) |
| `ffffff03` | **command pipe** — write request, read response |
| `ffffff04` | state, reads `00` |
| `ffffff09` | serial (ASCII above) |
| `ffffff81` (2nd service `ffffff80`) | reads `010000000000` |

## 3. Packet framing (over `ffffff03`)

- Request: `[opcode, payload...]`
- Response: `[opcode, status, payload...]` — echoed opcode, then a status byte.
- Status codes observed:

| Status | Meaning |
|---|---|
| `00` | SUCCESS |
| `04` | UNABLE (unknown/unsupported command or params) |
| `05` | BUSY |
| `06` | INVALID_PARAM (or schedule index out of range) |
| `09` | ALREADY_SET |
| `0e` | NOT_FOUND (schedule remove: no matching record) |
| `0f` | BAD_LENGTH (wrong packet size) |
| `0c` | returned for all unknown opcodes in the 0x00–0x5c sweep |

## 4. Commands

Hex opcodes. Responses shown as observed.

### Core state

| Cmd | Request | Response | Semantics |
|---|---|---|---|
| `0x06` version | `0600` | `0600 0100 0905 000564` | firmware/version info |
| `0x07` flags | `07` | `0700 0000 1003` | flags; byte 4 observed `10`/`00` across sessions (mode-correlated?, unresolved) |
| `0x0d` state read | `0d` | `0d00 02` | constant `02` in every mode × power state tested; **not** mode or power |
| `0x14` read | `14` | `1400 [cur] [set] 8000fa 8000fa` | `cur` = current brightness, `set` = configured brightness; attr tail constant |
| `0x19` read brightness | `19` | `1900 [brightness] 000000000000` | same brightness, zero padding |
| `0x20` power read | `20` | `2000` + 10-byte payload | **real metering under load** (verified with a 5.3 W lamp): `b0b1` = current (mA, BE u16), `b2b3b4` = active power (mW, BE 24-bit; 596/1046/1948/4647/5118 mW at 10/25/50/75/100 % dim — scales with brightness), `b5b6` = power factor ×1000 (≈0.45 for this LED), `b7` = 0/1, `b8b9` = noisy (b9 varies on **every** read, loaded or not — ADC noise). All-zero payload except noise bytes when off. |
| `0x3a` | `3a` | `3a00 0019` | constant in both modes with any payload byte 0–5 (earlier `3a04` UNABLE seen once, unreproduced) |

### Power control

| Cmd | Request | Response |
|---|---|---|
| `0x17` ON | `1700 000000 [B] 000000` (B = brightness 1–100 at byte 5) | `1700` |
| `0x18` OFF | `18000000` (4 bytes; bare `18` → `180f` BAD_LENGTH) | `1800` |
| `0x97`/`0x98` | mirror variants of 0x17/0x18 seen in a deep session | `9700` / `98xx` |

### Mode

| Cmd | Request | Response |
|---|---|---|
| `0x10` set mode | `1000` = appliance, `1001` = dimmable | `1000` |
| `0x11` get mode | `1100` | `1100 00` (appliance) / `1100 01` (dimmable) — payload byte 2 is the mode |

### Clock

| Cmd | Request | Response |
|---|---|---|
| `0x08` set | `08 [yr_hi yr_lo mo day weekday hh mm ss]` | `0800` |
| `0x09` get | `09` | `0900 [yr_hi yr_lo mo day weekday hh mm ss]` — echoes exactly |

Weekday byte from the official app formula: `((time.weekday() + 1) % 7) + 1`
(Monday = 2 … Sunday = 1). Verified round-trip: `08 07ea 0c 09 04 0d 04 08`
→ `0900 07ea0c09040d0408`. Factory default when unset: 2015-06-22 11:12:15
(`07df 06 16 02 11 12 15`).

### Attributes (`0x15`/`0x16`)

- Get: `16` → `1600 [7-byte payload]`, e.g. `64 80 00 fa 80 00 fa`.
- Set: `15 [7-byte payload]` → `1500`. Persisted; readable back via `0x16`
  and reflected in `0x14` byte 2 ("set brightness").
- Payload byte 0 = configured brightness (verified: set `0x32` → `0x14` shows
  `00 32 ...`, restore → `64`). Bytes 1–6 (`80 00 fa 80 00 fa`) accepted but
  their effect is unverified.

### Schedules

Record (10 bytes): `[id=00, action, 00, 00, hh, mm, ss, weekdays, enabled, 00]`
- action: `01` = ON, `02` = OFF; weekdays bitmask Sun-first (`7f` = all days);
  enabled: `01`.
- add: `33` + full record (11 bytes total, no separate parameter byte —
  the record's leading `00` *is* the first byte after the opcode;
  `33 00` + record → `330f` BAD_LENGTH) → `3300`
- get: `31 [idx]`, **1-based** → `3100 00 [record]`; out of range → `3106` +
  ten zero bytes
- remove: `34 00` + record[1:8] (9 bytes total, matches by content not index;
  leading byte must be `00` — `34 01 ...` → `3406` INVALID_PARAM). Status `0e`
  NOT_FOUND when no matching record; 7–8-byte packets → `340f` BAD_LENGTH.
- remove-all: `35 b4 3c` (46140 big-endian) → `3500`
- info: `30 00` → `3000 [count] 0a [gen] [tail_hi tail_lo]`
  - byte 2 = number of schedules stored; byte 3 = **max schedules (0x0a = 10)**
    (per byerlyb20/zuli's Android-app reconstruction).
  - `gen` = a generation byte that increments on schedule changes
    (`00` on a pristine device, `01` after the first change).
  - `tail` is deterministic per schedule content
    (1×ON@07:30 → `3dd9`, 1×OFF@22:15 → `0701`, both → `884e`,
    ON@07:31+OFF@22:15 → `29d1`, empty-after-removes → `ffff`,
    empty-after-remove-all → `0000`). **Not** any standard CRC-16
    (CCITT/KERMIT/etc. brute force over content variants failed); computed over
    raw flash state we can't observe. Treated as opaque.
- enable (`0x32`): every variant tried (`3200`, `3201`, `320001`, `320101`,
  `320000`, `320100`, full record) gets **no response at all**, and the
  record's enabled byte never changes. Silent/unimplemented over this pipe.

### Destructive

- `0x02` RESET: needs `02 02 00` then `59 5a` (22890 BE); guarded behind
  `--include-destructive` in the probe tools.
- `ffffff02` write `01`: connection kill/reboot trigger (see §2).

### Sweep results (0x00–0x5c+)

Unknown opcodes → status `0c`. `3b`/`3c` → `04`/`bad_length`. Commands
`0x3d`–`0x5c` all empty/unknown. `0x00`, `0x01`, `0x03`–`0x05` → status `0c`.

## 5. Unresolved items

1. ~~`0x20` trailing 2 volatile bytes~~ — **resolved**: payload is a real power
   meter (current mA / power mW / power factor); the final byte is ADC noise.
2. Info `tail` hash algorithm (opaque but content-deterministic).
3. ~~`0x07` flags byte 4~~ — **resolved**: `0x07` returns `0700 00000000` in
   both modes; the earlier `1003`/`0003` tails were transient, not mode flags.
4. Attribute payload bytes 1–6 semantics.
5. Advertising bytes 3–4 small counter.
6. `0x32` schedule-enable: silent; may need the notification subscription on
   `ffffff03` or a different transport.

Prior art: [byerlyb20/zuli](https://github.com/byerlyb20/zuli) reconstructed
the protocol from the Android app and documents (untested there) the energy
commands `0x21` INFO / `0x22` ACCUM / `0x23` LATCH / `0x24` LATCH_RESET_ALL,
`0x0a`/`0x0b` NETWORK_SET/GET, `0x50`/`0x51` DEFAULT_OUTPUT, `0x7e` BOOKMARK,
`0x7f` BATCH, and its `0x20` decode (irms/power/power-factor/voltage). Our
probes confirmed the current/power fields and the volatile tail.

## 6. Probe tooling

The probing scripts are vendored into this repository under
[`probe/`](https://github.com/lsanwick/zuli-go/tree/main/probe) (they were
originally written for Python/bleak in `tools/` of the `lsanwick/zuli`
repository, before the Go implementation existed; see `probe/README.md`
for setup and safety notes):

- `probe/probe_common.py` — connection helpers, session logging.
- `probe/probe_scan.py`, `probe/probe_gatt.py` — discovery and GATT enumeration.
- `probe/probe_send.py` — send an explicit raw packet, log the response.
- `probe/probe_sweep.py` — opcode sweep (destructive commands excluded by default).
- `probe/probe_gaps.py`, `probe_gaps2.py`, `probe_gaps3.py`, `probe_gaps4.py` —
  experiment batteries (gaps2 order: baseline, statecorr, removelens, infotrail,
  attr, sched_enable, cmd3a, advcorr, writeonly2 — writeonly2 always last).
- `probe/probe_deep.py`, `probe/probe_params.py` — deep sessions and parameter scans.
- `probe/fit_infotail.py`, `probe/fit_infotail2.py`, `probe/lin_test.py` —
  offline brute-force analysis of the schedule-info tail hash (§5).
- Sessions live in `probe_results/<timestamp>-<name>/*.jsonl`, vendored in
  this repo (see the link above).
