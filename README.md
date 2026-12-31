![Droomberg: low-latency trading terminal, designed from the silicon up](docs/images/droomberg-hero-3d.png)

# Droomberg

**A hypothetical Bloomberg-style terminal for low-latency trading, designed from the silicon up.**

Four small machines stack into one desk-side tower. Each has one screen and one job. The project covers the whole system: power, boards, chip logic, hardware abstraction layer (HAL) and firmware.

> **Status: design stage.** The pictures and animation are 3D renders of the planned hardware. Nothing has been built or measured yet. Finished work will be added as each phase is completed.
>
> Droomberg is an independent project. It is not affiliated with or endorsed by Bloomberg L.P.

![Animation: four machines stack, the screens turn on, the link slides in and a cartridge is swapped](docs/images/readme/droomberg-animation.webp)

## The idea

Trading desks control very fast automated systems with ordinary computers and software buttons. If the software hangs, so does the stop button.

Droomberg puts the critical path in dedicated hardware. Risk limits and order blocking are designed to keep working even if a display, the host PC or the firmware has crashed.

## Four machines, one job each

| Machine | Screen shows |
|---|---|
| **A: Latency** | The full spread of response times, including the slow outliers that an average hides |
| **B: Temperature** | Temperature over time against its limit |
| **C: Link** | The connection between all four machines |
| **D: Kill switch** | Whether orders are live or blocked |

The screens only display. They are isolated from the risk path, so a frozen screen cannot affect order blocking.

| Front | Side |
|---|---|
| ![One machine from the front](docs/images/readme/unit-front.jpg) | ![One machine from the side, with its open-cell vent](docs/images/readme/unit-side.jpg) |

Air passes through open-cell metal windows in the side walls, so dust does not settle into vents on top. In the current model each machine is 230 × 230 × 65 mm.

## Swap a cartridge, not the machine

![Rear of the tower with the link, covers and cartridges](docs/images/readme/tower-rear.jpg)

Connectors wear out, break and can be tampered with. Here every rear connector sits in a removable cartridge, so a damaged or suspect one can be replaced without replacing the machine.

Each machine has ten bays:

| Bay | Fitted with |
|---|---|
| 1 | Link cartridge, joined to its neighbours by a flexible section to form one spine |
| 2 to 6 | Free, closed with pull-out covers |
| 7 | Fibre |
| 8 | Two USB-C ports |
| 9 | Ethernet |
| 10 | USB-C power |

![One machine with its four standard cartridges laid out](docs/images/readme/unit-rear.jpg)

## Inside

| Part | Role |
|---|---|
| **Reflex side (FPGA)** | Pre-trade risk checks, order gate, kill latch, latency timestamps |
| **Control side (microcontroller)** | Manages power and health, talks to the host and the FPGA |
| **Visual side (separate processor)** | Drives the screens. It can fail without affecting risk control |
| **Power** | Multi-rail supply with sequencing, monitoring and fault logging, built on Infineon power devices |

The tower is for control and monitoring. The time-critical trading path belongs in a rack close to the exchange, because distance alone makes a desk too slow.

```text
  Desk                                     Rack near the exchange
  +-----------------------------+          +---------------------------+
  | Droomberg tower             |          | FPGA                      |
  |                             |  secure  |  risk checks -> order gate|--> exchange
  | Microcontroller + FPGA      |<-------->|  kill latch, timestamps   |
  | Screens (isolated)          |   link   |                           |
  +-----------------------------+          +---------------------------+
```

If the link is lost, the rack side must move to a safe state by itself. The first prototype puts both sides on one bench and uses simulated market data.

## Design rules

1. **Block orders first, then drop the link.** The FPGA stops new orders at the gate. Turning off the optical transmitter is a slower second step.
2. **Latch the first edge.** Mechanical contacts bounce for milliseconds, so a kill must act on the first edge and stay latched until a deliberate reset.
3. **Fail safe.** A broken kill input, lost power, a lost link or a missing heartbeat all stop trading.
4. **Firmware cannot override a kill.** It can report the state and request a reset, but cannot hold the gate open.
5. **A kill never cuts a frame in half.** A message already being sent finishes cleanly. The next one is blocked.
6. **Blocking is not cancelling.** Orders already resting at the exchange need a separate cancel path, which must stay available after a kill.
7. **No performance claim without a measurement.** Each figure is published with its test setup and its full distribution, not only the best case.

## Open design decisions

These are not settled yet, and each one will be closed in phase 1:

- **How a kill is triggered.** Machine D shows the kill state. The physical control that triggers it, and its direct wiring to the FPGA, still has to be designed.
- **Who may enable live orders.** The method for confirming the operator before orders go live.
- **Trusting a cartridge.** Swapping one removes a bad part, but the machine also has to detect and isolate it.
- **Bay keying.** How the bays stop a cartridge being fitted in the wrong place.
- **Hardware split.** Which boards sit in which of the four machines.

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
| **2. Firmware** | Kill input handling, state machine, health monitoring, logging | Passes all tests against the simulated chip, including injected faults |
| **3. HAL** | Clean layer between firmware and hardware registers | The same firmware runs on the simulated chip and on a real board |
| **4. Chip logic** | Kill latch, risk checks, order gate, timestamps | Passes simulation and formal checks, and replaces the simulated chip |
| **5. FPGA prototype** | Logic running on a development board | Kill and risk-check latency measured on real hardware |
| **6. Power and PCB** | Schematic, layout, Infineon power stage, bring-up | All rails meet the requirements under load |
| **7. Enclosure** | Machined body, cartridge bays, link, cooling | A complete four-machine tower runs the full demo |
| **8. Custom chip (optional)** | Small open-source ASIC of the kill and risk block | Fabricated silicon tested against the same test suite |

The register map is fixed in phase 1, because firmware, HAL and chip logic all depend on it.

## Repository layout

The folders are placeholders for now. Each one says what will go there.

| Folder | Phase | Contents |
|---|---|---|
| [`docs/`](docs/) | 1 | System requirements, fault list, interfaces and register map. |
| [`docs/images/`](docs/images/) | all | Hero image, renders, block diagrams, photos and measurement plots. |
| [`firmware/`](firmware/) | 2 | Kill input handling, state machine, health monitoring and fault logging. |
| [`hal/`](hal/) | 3 | The layer between firmware and hardware registers. The same firmware runs on the simulated chip and on a real board. |
| [`rtl/`](rtl/) | 4 | Kill latch, risk checks, order gate and timestamps. Selected finished modules only. |
| [`sim/`](sim/) | 2 and 4 | Simulated chip, test benches, fault injection and formal checks. |
| [`fpga/`](fpga/) | 5 | Development board setup, constraints and build notes. |
| [`power/`](power/) | 6 | Power budget, sequencing, Infineon part selection and bench test results. |
| [`pcb/`](pcb/) | 6 | Board overview, renders and bring-up notes. Full board sources remain private. |
| [`enclosure/`](enclosure/) | 7 | Stackable machined body, cartridge bays, link and cooling. |
| [`asic/`](asic/) | 8 | Small open-source ASIC of the kill and risk block. |
| [`measurements/`](measurements/) | 5 onwards | Latency, power and thermal results, each with its test setup and full distribution. |

## What will be measured

- Time from kill-switch edge to order gate closed
- Time from kill-switch edge to optical transmitter off
- Delay added by the risk checks
- Behaviour with the host crashed, firmware hung, link lost and power removed
- Temperature of each machine alone and inside the full stack
- Power rail ripple, load response and temperature

## Main risks

| Risk | Response |
|---|---|
| Scope is too large for one person | Finish the kill and risk path first. Everything else depends on it |
| High-speed PCB layout is difficult | Prove the logic on a development board before designing one |
| Stacked machines heat each other | Simulate airflow, then test the full stack under load |
| Custom board costs | Order only after design review and power simulation |
| Real exchange access is expensive and regulated | Use simulated and recorded market data. No live trading |

## Longer-term vision

These ideas are outside the first prototype:

- Minimal terminal system driven by short keyboard commands
- Pre-paired, encrypted connection between tower and rack
- Signed, verified strategy modules loaded onto the FPGA
- Tower and rack offered together as a managed service

## Publishing

Only finished and tested work will be added here: documentation, measurements, demos and selected modules. Full board sources and the complete chip logic will remain private.

© 2026 Kartik Rao. All rights reserved.
