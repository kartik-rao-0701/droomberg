# Hypothetical Bloomberg

**A hypothetical Bloomberg-style terminal for high-frequency trading (HFT).**

Hypothetical Bloomberg is a desk-side control surface for automated trading, with a hardware kill path and an FPGA pre-trade risk gate. Designed from the ground up: power, board, chip logic, HAL and firmware.

> **Status: planning.** Nothing has been built or measured yet. This repository holds the plan and an empty folder structure. Finished work will be added as each phase is completed.
>
> Hypothetical Bloomberg is an independent project. It is not affiliated with or endorsed by Bloomberg L.P.

## The idea

Trading desks control very fast automated systems with ordinary keyboards and software buttons. If the software hangs, so does the stop button.

This project puts the critical controls in dedicated hardware. A physical switch, risk limits and order blocking keep working even if the display, the host PC or the firmware has crashed.

## What it is

| Part | Role |
|---|---|
| **Control deck** | Colour-coded mechanical keys, machined rotary knobs, guarded kill switch, operator authentication |
| **Reflex side (FPGA)** | Pre-trade risk checks, order gate, kill latch, latency timestamps |
| **Control side (microcontroller)** | Scans the controls, manages power and health, talks to the host and the FPGA |
| **Visual side (separate processor)** | Order book depth, positions and latency display. It can fail without affecting risk control |
| **Power** | Multi-rail supply with sequencing, monitoring and fault logging, built on Infineon power devices |

### Controls

- **Keys:** HEDGE, FLATTEN, CANCEL ALL, AGGRESS, PASSIVE, PAUSE
- **Knobs:** spread offset, inventory skew, maximum order size
- **Kill switch:** guarded, wired directly to the FPGA, independent of firmware
- **Authentication:** a hardware security key is required before live orders are enabled

## Where it sits

The deck is for control and monitoring. The time-critical trading path belongs in a rack close to the exchange, because distance alone makes a desk too slow.

```text
  Desk                                     Rack near the exchange
  +-----------------------------+          +---------------------------+
  | Keys, knobs, kill, auth     |          | FPGA                      |
  |            |                |  secure  |  risk checks -> order gate|--> exchange
  | Microcontroller + deck FPGA |<-------->|  kill latch, timestamps   |
  | Display (isolated)          |   link   |                           |
  +-----------------------------+          +---------------------------+
```

If the link is lost, the rack side must move to a safe state by itself. The first prototype puts both sides on one bench and uses simulated market data.

## Design rules

1. **Block orders first, then drop the link.** The FPGA stops new orders at the gate. Turning off the optical transmitter is a slower second step.
2. **Latch the first switch edge.** Contacts bounce for milliseconds, so the kill must act on the first edge and stay latched until a deliberate reset.
3. **Fail safe.** A broken kill-switch wire, lost power, a lost link or a missing heartbeat all stop trading.
4. **Firmware cannot override a kill.** It can report the state and request a reset, but cannot hold the gate open.
5. **A kill never cuts a frame in half.** A message already being sent finishes cleanly. The next one is blocked.
6. **Blocking is not cancelling.** Orders already resting at the exchange need a separate cancel path, which must stay available after a kill.
7. **No performance claim without a measurement.** Each figure is published with its test setup and its full distribution, not only the best case.

## Power

Infineon is the chosen vendor for the main power devices. Each part will be selected against written requirements: voltage, load current, ripple, transient response, efficiency, temperature, protection and availability.

Planned work:

- Power budget for every rail, with margins
- Power-up and power-down sequencing for the FPGA
- Input protection: reverse polarity, surge, inrush and overcurrent
- Voltage, current and temperature monitoring, with fault logging
- Bench tests: ripple, load steps, efficiency and thermal behaviour

## Build plan

Firmware comes first, then the HAL, then the chip. Firmware is developed against a simulated chip, so it can be tested before any hardware exists.

| Phase | Work | Done when |
|---|---|---|
| **1. Requirements** | System requirements, fault list, interfaces, register map | Every requirement has a planned test |
| **2. Firmware** | Control scanning, state machine, health monitoring, logging | Passes all tests against the simulated chip, including injected faults |
| **3. HAL** | Clean layer between firmware and hardware registers | The same firmware runs on the simulated chip and on a real board |
| **4. Chip logic** | Kill latch, risk checks, order gate, timestamps | Passes simulation and formal checks, and replaces the simulated chip |
| **5. FPGA prototype** | Logic running on a development board | Kill and risk-check latency measured on real hardware |
| **6. Power and PCB** | Schematic, layout, Infineon power stage, bring-up | All rails meet the requirements under load |
| **7. Enclosure** | Machined body, key layout, knobs, cooling | A complete deck runs the full demo |
| **8. Custom chip (optional)** | Small open-source ASIC of the kill and risk block | Fabricated silicon tested against the same test suite |

The register map is fixed in phase 1, because firmware, HAL and chip logic all depend on it.

## Repository layout

The folders are placeholders for now. Each one says what will go there.

| Folder | Phase | Contents |
|---|---|---|
| [`docs/`](docs/) | 1 | System requirements, fault list, interfaces and register map. |
| [`docs/images/`](docs/images/) | all | Hero image, block diagrams, photos and measurement plots. |
| [`firmware/`](firmware/) | 2 | Control scanning, state machine, health monitoring and fault logging. |
| [`hal/`](hal/) | 3 | The layer between firmware and hardware registers. The same firmware runs on the simulated chip and on a real board. |
| [`rtl/`](rtl/) | 4 | Kill latch, risk checks, order gate and timestamps. Selected finished modules only. |
| [`sim/`](sim/) | 2 and 4 | Simulated chip, test benches, fault injection and formal checks. |
| [`fpga/`](fpga/) | 5 | Development board setup, constraints and build notes. |
| [`power/`](power/) | 6 | Power budget, sequencing, Infineon part selection and bench test results. |
| [`pcb/`](pcb/) | 6 | Board overview, renders and bring-up notes. Full board sources remain private. |
| [`enclosure/`](enclosure/) | 7 | Machined body, key layout, knobs and cooling. |
| [`asic/`](asic/) | 8 | Small open-source ASIC of the kill and risk block. |
| [`measurements/`](measurements/) | 5 onwards | Latency, power and thermal results, each with its test setup and full distribution. |

## What will be measured

- Time from kill-switch edge to order gate closed
- Time from kill-switch edge to optical transmitter off
- Delay added by the risk checks
- Behaviour with the host crashed, firmware hung, link lost and power removed
- Power rail ripple, load response and temperature

## Main risks

| Risk | Response |
|---|---|
| Scope is too large for one person | Finish the kill and risk path first. Everything else depends on it |
| High-speed PCB layout is difficult | Prove the logic on a development board before designing one |
| Custom board costs | Order only after design review and power simulation |
| Real exchange access is expensive and regulated | Use simulated and recorded market data. No live trading |

## Longer-term vision

These ideas are outside the first prototype:

- Integrated desk unit with a dedicated low-latency display
- Minimal terminal system driven by short keyboard commands
- Pre-paired, encrypted connection between deck and rack
- Signed, verified strategy modules loaded onto the FPGA
- Deck and rack offered together as a managed service

## Publishing

Only finished and tested work will be added here: documentation, measurements, demos and selected modules. Full board sources and the complete chip logic will remain private.

© 2026 Kartik Rao. All rights reserved.
