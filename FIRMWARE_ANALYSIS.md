# Firmware Analysis

This document summarizes the current static reverse engineering of
`proshivka.bin`. Addresses are given as file offsets and C167 runtime addresses
where useful.

## Identity

- Firmware image: `proshivka.bin`
- Size: `524288` bytes (`0x80000`)
- SHA256: `ec9a74211bc191bef53386020f15a43b8a5927d690c39309e48179027fcd1e2e`
- Format: raw flash dump, not ELF/HEX.
- CPU family used for disassembly: Infineon C167CS / C166, little endian.
- ECU family: Siemens/Continental Sirius D42.
- Vehicle family from public part cross-references: Chevrolet Aveo/Kalos 1.2.
- Key strings found in the dump:
  - file `0x003f80`: `5WY1E57G--01173461066   07125012203957KR77147611D0`
  - file `0x008000`: `90010000D1090010111D...9004H2B40000`
  - file `0x0080ec`: `D10900.DAT`

## Addressing Model

The useful C167 memory model is:

- Full flash image imported at runtime `0x080000-0x0fffff`.
- First `0xC000` bytes mirrored at low runtime `0x000000-0x00bfff`.
- XRAM: `0x00c000-0x00e7ff`.
- CAN2 register/message-object area: `0x00ee00-0x00eeff`.
- CAN1 register/message-object area: `0x00ef00-0x00efff`.
- ESFR: `0x00f000-0x00f1ff`.
- IRAM/SFR: `0x00f600-0x00ffff`.

This matters because C166 code uses low addressing and DPP/page registers. Some
low mirror references can be immediate values or context constants; only main
flash accesses in `0x088000-0x08ffff` are treated as confirmed calibration
reads.

## File Layout

| File range | Runtime range | Status | Meaning |
| --- | --- | --- | --- |
| `0x00000-0x003ff` | `0x080000-0x0803ff` | confirmed | C166 vector table. Reset vector jumps to `0x000444` in the low mirror. |
| `0x00444-0x007da` | `0x080444-0x0807da` | confirmed | Reset, bus setup, watchdog setup, RAM/peripheral self-test chain. |
| `0x003e70-0x003fff` | `0x083e70-0x083fff` | confirmed | ECU ID strings and part metadata. |
| `0x04000-0x07fff` | `0x084000-0x087fff` | confirmed | Erased gap. |
| `0x08000-0x0ffff` | `0x088000-0x08ffff` | high confidence | Main 32 KiB calibration block. |
| `0x10000-0x10bff` | `0x090000-0x090bff` | confirmed | Main vector/thunk/program metadata area. |
| `0x11100-0x12eff` | `0x091100-0x092eff` | confirmed | Program data/code region. |
| `0x13000-0x468ff` | `0x093000-0x0c68ff` | confirmed | Main program code and constants. |
| `0x4ff00-0x4ffff` | `0x0cff00-0x0cffff` | candidate | Erased tail page except final marker/checksum-like dword `9b cc db 00` at file `0x4fffc`. |
| `0x50000-0x7ffff` | `0x0d0000-0x0fffff` | confirmed | Erased flash (`0xff`). |

## Confirmed Code Landmarks

- `0x000000`: low vector `JMPS 0x000444`.
- `0x000444 RESET_handler`:
  - sets `DPP0=0x22`, `DPP1=0x24`, `DPP2=0x23`;
  - enables external peripherals with `XPERCON=0x0c03`;
  - configures `ADDRSEL1..4`, `BUSCON0..4`, stack, and watchdog;
  - runs register/RAM self-tests using `0x5555` and `0xaaaa` patterns.
- Reset/startup self-test chain:
  - tests internal/SFR RAM around `0xf226-0xfdfa`;
  - tests `0xe000-0xe790`;
  - tests XRAM `0xc000-0xd7fe`;
  - temporarily switches low mapping with `ADDRSEL2=0x0883` and tests
    `0x0000-0x3ffe`;
  - restores `ADDRSEL2=0x2000`;
  - tests CAN1 RAM/peripheral range `0xef00-0xefff`;
  - tests CAN2 RAM/peripheral range `0xee00-0xeeff`;
  - enters foreground/init logic at `0x0003f0`.
- `0x0003f0` foreground/init entry:
  - validates boot/config words through helpers at `0x0010ce` and `0x0010a0`;
  - calls `0x000efa` for a validation/copy/check style routine;
  - fallback/init path calls `0x001ce4`, `0x001c52`, `0x001834`, and `0x001874`.

## Subsystem Map

The firmware is strongly interrupt-driven. Current function names are based on
the C167 vector table and direct SFR/register usage.

| Subsystem | Functions / addresses | Evidence | Meaning |
| --- | --- | --- | --- |
| Startup/self-test | `0x000444`, `0x000598-0x0007da`, `0x0003f0` | DPP/BUSCON/ADDRSEL/XPERCON/WDT and RAM/peripheral tests | CPU, bus, RAM, CAN RAM/peripheral, and low mapping initialization. |
| Foreground/init | `0x0003f0`, `0x0010a0`, `0x0010ce`, `0x000efa`, `0x001c52`, `0x001ce4`, `0x001834`, `0x001874` | direct calls from startup | Boot/config validation and diagnostic state initialization. |
| Serial diagnostics | `0x003880 S0RINT_handler`, `SCTINT_handler`, `SCRINT_handler`, `SCEINT_handler` | `S0RIC`, serial state RAM near `0x00c11a`, jump table at `0x0003ca` | Diagnostic receive/transmit state machine, likely K-line style. |
| CAN | `0x09b13c XP0INT_handler`, `0x09b210 XP1INT_handler` | direct `C1*` and `C2*` register/message-object access | CAN1 and CAN2 interrupt/mailbox handling. |
| Engine event / timer core | `0x09829a CC9INT_handler`, `T5INT_handler`, `T6INT_handler`, `CC24INT_handler`, `CC0INT_handler`, `CC29INT_handler`, `CC5-CC8` family | heavy `CC*`, `T*`, `CCM*`, `T01CON`, `T78CON`, `P2` usage | Crank/cam/event scheduling and compare-output candidates. |
| Paired compare outputs | `0x099828 CC1INT_handler`, `0x099e98 CC2INT_handler` | shared calibration gates and different `P2` output bit handling | Two related output events. Exact actuator is not proven. |
| ADC / analog | `0x09c42e ADEINT_handler`, `ADCINT` vector | `ADCON` and analog interrupt path | Sensor conversion/ADC service candidate. |

## Serial Diagnostic State Machine

`S0RINT_handler` at `0x003880` clears `S0RIC`, reads state from RAM near
`0x00c11a`, and dispatches through a 16-entry jump table at low address
`0x0003ca`.

Valid current state targets:

```text
0x38a2 0x38ec 0x3992 0x39ba 0x39ee 0x3a1e 0x3a60 0x3aa6
0x3acc 0x3aec 0x3b22 0x3b64 0x3b9a 0x3bd4 0x3c10 0x3c3a
```

On one receive/error/state path it calls a helper thunk, clears/reset serial
state around `0x00c178-0x00c17a`, and sets bit 9 in `0x00fd02`.

## CAN

- `0x09b13c XP0INT_handler`: confirmed CAN1 path.
  - Reads `C1IR`, `C1CSR`, `C1MCR15`, `C1MCFG15`.
  - Copies mailbox data into RAM around `0x00f752`.
- `0x09b210 XP1INT_handler`: confirmed CAN2 path.
  - Uses the `0x00ee..` CAN2 register/message-object area.

## Timer / Engine Event Scheduling

High-signal timer/capture/output handlers:

- `0x09829a CC9INT_handler`
  - strongest engine position/scheduling candidate;
  - gates a large path on calibration byte `0x088631`;
  - samples `P2`;
  - manipulates `T5`, `T6`, `T7`, `T0`, `CAPREL`;
  - enables/disables `CC24IC`, `CC9IC`, and `CC15IC`.
- `0x099828 CC1INT_handler` and `0x099e98 CC2INT_handler`
  - paired compare-channel path;
  - share calibration gates at `0x088649`, `0x08864a`, `0x088438`,
    `0x08f7fd`, and the indexed table at `0x08cefe`;
  - clear different `P2` bits, suggesting related output events.
- `CC5INT_handler`, `CC6INT_handler`, `CC7INT_handler`, `CC8INT_handler`
  - similar 139-instruction handlers;
  - heavy `CCM1/CCM2`, compare, and GPIO/state usage.
- `CC29INT_handler`, `CC0INT_handler`, `CC24INT_handler`, `T5INT_handler`,
  `T6INT_handler`
  - large timing/event paths with many timer and state references.

## Confirmed Direct Calibration Reads

These are direct reads from the main calibration block `0x088000-0x08ffff`.
Names are still candidates because no matching A2L/DAMOS symbols are available.

| Runtime address | File offset | Value | Read from | Current meaning |
| --- | --- | --- | --- | --- |
| `0x088631` | `0x08631` | `0x01` | `CC9INT_handler` | Enables a substantial timer/capture scheduling branch. |
| `0x088649` | `0x08649` | `0x00` | `CC1INT_handler`, `CC2INT_handler` | Feature/diagnostic gate for paired compare-channel logic. |
| `0x08864a` | `0x0864a` | `0x00` | `CC1INT_handler`, `CC2INT_handler` | Mode selector used if `0x088649 != 0`. |
| `0x088438` | `0x08438` | `0x00` | `CC1INT_handler`, `CC2INT_handler` | Threshold paired with `0x08f7fd`. |
| `0x08f7fd` | `0x0f7fd` | `0x01` | `CC1INT_handler`, `CC2INT_handler` | Counter/threshold source compared to `0x088438`. |
| `0x08cefe` | `0x0cefe` | 256 zero bytes | `CC1INT_handler`, `CC2INT_handler` | Indexed byte table read through `0x00cefe + state`; candidate blanking/permission table. |

## Calibration Block Structure

The 32 KiB region `0x08000-0x0ffff` in file offsets, or
`0x088000-0x08ffff` at runtime, is the main calibration block.

Important structure found in that block:

- A dense count-prefixed array catalog:
  - file `0x09374-0x09d06`;
  - runtime `0x089374-0x089d06`;
  - 127 consecutive arrays;
  - format: `uint16 count` followed by `count` little-endian `uint16` values.
- Candidate axis classes:
  - `rpm_like`: 8
  - `load_or_map_like`: 26
  - `fixed_point_like`: 23
  - `lambda_or_ratio_like`: 1
  - `temperature_like`: 1
  - many generic or table-value arrays.

High-signal axes:

| Runtime address | Count | Candidate type | Values |
| --- | ---: | --- | --- |
| `0x0893b4` | 20 | RPM | `600 800 1000 1200 1500 1800 1900 2200 2500 2800 2950 3100 3300 3800 4000 4300 4700 5100 5500 6000` |
| `0x089444` | 9 | load/MAP/TPS | `0 40 80 120 160 200 280 360 480` |
| `0x089538` | 20 | RPM | `600 850 1000 1200 1400 1600 1800 2000 2200 2400 2600 3000 3200 3600 3800 4000 4400 4800 5200 6000` |
| `0x089a10` | 16 | RPM | `1000 1200 1400 1600 1800 2000 2200 2400 2800 3200 3400 3600 3800 4200 4400 4800` |
| `0x089b00` | 12 | ratio-like | `982 998 1007 1011 1013 1015 1054 1074 1085 1095 1105 1115` |
| `0x089c82` | 8 | load/MAP/TPS | `40 80 120 200 280 400 600 800` |
| `0x089c94` | 20 | RPM | `600 800 1000 1200 1400 1500 1600 1800 2200 2600 2800 3200 3600 3800 4000 4200 4400 4800 5400 6000` |

## Candidate Maps / Tables

Several table-shaped regions were extracted by static scanning. They are real
smooth matrix-like data blocks, but semantic names remain candidates until
lookup/interpolation code is tied to them.

| ID | Runtime address | Shape | Value range | Candidate meaning |
| --- | --- | --- | --- | --- |
| `M001` | `0x08d4a4` | 12x12 | `0x0205..0x6000` | Strongest large rising surface; main fuel, air-charge, or torque candidate. |
| `M002` | `0x08e050` | 12x12 | `0x0000..0x0ccd` | Fixed-point correction/limit candidate. |
| `M003` | `0x08e170` | 12x12 | `0x0000..0x0ccd` | Fixed-point correction/limit candidate related to `M002`. |
| `M004` | `0x08d730` | 12x12 | `0x0000..0x947b` | Fixed-point correction or limiter candidate. |
| `M005` | `0x08e3b0` | 12x12 | `0x0c7b..0x8888` | Repeated fixed-point table-family candidate. |

Automatic 16-bit matrix scan currently ranks these starts highly:

```text
0x08d4a4 12x12 0x0205..0x6000
0x08e050 6x8  0x090c..0x0ccd
0x08e2b6 12x12 0x0000..0x8888
0x08ddfa 6x6  0x0448..0xffff
0x08b08e 12x12 0x2e2e..0x94b0
```

Similar Sirius-family shape scanning with 9x20/20x9 dimensions keeps
`0x08d4a4`, `0x08b08e`, and `0x08e288` high in the triage list, but this does
not prove fuel/ignition/lambda labels.

## Likely Calibration Content

Based on the ECU family, the detected axes, the detected table shapes, and the
confirmed sensor/actuator style of this Sirius D42 class, the calibration block
is expected to contain:

- base fuel / injection quantity / pulsewidth or air-charge maps;
- ignition advance and dwell/scheduling maps;
- RPM/load axes for main operating maps;
- coolant and intake-air temperature corrections;
- idle speed and idle actuator limits;
- startup and warmup corrections;
- acceleration/deceleration enrichment and fuel-cut thresholds;
- fan/temperature thresholds;
- diagnostic thresholds and plausibility limits;
- closed-loop fuel target, gains, enable thresholds, and limits.

Live short-term/long-term adaptive corrections are not expected to be fixed
flash maps. Flash normally stores targets, gains, enable thresholds, limits, and
defaults; learned correction values live in RAM or adaptation storage.

## Checksum / Tail Marker

The only non-`0xff` bytes after the active program/body area are final bytes at
file `0x4fffc-0x4ffff`:

```text
9b cc db 00
```

Little-endian value: `0x00dbcc9b`.

Simple probes did not decode it as a common byte sum, word sum, CRC32, or their
simple complements over the active regions. It remains a candidate proprietary
checksum, marker, or seed.

## Current Limits

- The current analysis is static only.
- Several foreground/startup areas still need manual function-boundary cleanup.
- Direct Ghidra xrefs do not reveal most calibration reads because C166
  DPP/indexed addressing and computed pointers hide many references.
- Exact labels such as main fuel, spark advance, target ratio, torque, idle, or
  sensor correction need one of:
  - matching A2L/DAMOS/OLS metadata;
  - manual recovery of lookup/interpolation routines;
  - dynamic traces on a running ECU or emulator.

## Next Reverse-Engineering Steps

1. Promote and clean functions around `0x0003f0`, `0x000efa`, `0x001874`, and
   related init/foreground code.
2. Find lookup/interpolation routines that consume the count-prefixed array
   catalog at `0x089374-0x089d06`.
3. Tie matrix starts such as `0x08d4a4`, `0x08e050`, `0x08b08e`, and `0x08e288`
   to their callers.
4. Trace `CC9`, `CC1`, `CC2`, and the large `CC*/T*` handlers to specific
   engine events and output pins.
5. Separate confirmed labels from candidate map labels as more xrefs/data-flow
   evidence is recovered.
