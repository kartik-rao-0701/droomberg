![Droomberg: people and AI trade side by side. Designed from the silicon up.](docs/images/droomberg-hero-3d.png)

# Droomberg

**A hypothetical Bloomberg alternative where people and AI models trade side by side, designed from the silicon up.**

Droomberg is a small, stackable computer for local AI. One machine is meant to serve a small trading team. Four machines join into one tower for a whole firm, or work as one larger local AI computer. The project covers the whole system: trading software, local AI, power, boards, chip logic, hardware abstraction layer (HAL) and firmware.

> **Status: design stage.** The pictures and animation are 3D renders of the planned hardware. Nothing has been built or measured yet. Finished work will be added as each phase is completed.
>
> Droomberg is an independent project. It is not affiliated with or endorsed by Bloomberg L.P.

![Animation: four machines stack, their trader screens turn on, one spine slides in, a cartridge is swapped and cables plug into every machine](docs/images/readme/droomberg-animation.webp)

## Start with one. Grow when you need.

![Motion graphic: one machine games, runs AI or trades; AI cartridges and a graphics card are added; the stack grows to two, then four machines; a router and a power unit go on top](docs/images/readme/grow.webp)

No step is tied to one task. The owner chooses what the machines do and can change it later.

| | |
|---|---|
| ![One machine](docs/images/readme/grow-1.jpg) | **One machine.** One box for games, small local AI models or trading. It can be a personal computer one day and a small team's trading desk the next. |
| ![AI cartridges added](docs/images/readme/grow-2.jpg) | **Need more AI? Add AI cartridges.** Each one brings its own small AI processor. They take on AI work beside the main compute, so more models can run at once. |
| ![Graphics card connected](docs/images/readme/grow-3.jpg) | **Can't leave NVIDIA? Plug your card in.** The Blink cable carries PCIe out to a full-size graphics card in its own powered dock. This is the upgrade for heavy games, and it also helps with rendering and AI. |
| ![Two machines](docs/images/readme/grow-4.jpg) | **Two machines.** Twice the compute, split as needed: a heavy game on one while the other renders, runs AI or serves more traders. |
| ![Four machines](docs/images/readme/grow-5.jpg) | **Four machines.** One tower for heavy AI models, large render jobs or the whole trading team of a small firm. The link lets the machines share the work. |
| ![Router on top](docs/images/readme/grow-6.jpg) | **Add a router.** A machine fitted with network cartridges moves data between machines, storage and desks over faster ports. The compute machines stay free for compute. |
| ![Power unit on top](docs/images/readme/grow-7.jpg) | **Add a power unit.** Battery and DC output cartridges give more places to power extra equipment, and time to shut down safely in a power cut. |

Most games run on a single machine, so a second one helps by taking over the other work. Splitting one large AI model across machines depends on the speed of the link, which still has to be measured.

## One machine, any job

Ten bays at the back decide what a machine is. Change the cartridges and the same box does a different job. Its main compute stays inside in every setup.

| Want | Do this |
|---|---|
| **More storage?** | Fit storage cartridges and it becomes a NAS for the whole team |
| **Routing?** | Fit network cartridges and it becomes a router |
| **More AI?** | Fit AI cartridges beside the main compute |
| **A trading desk?** | Fit market feeds, precise time and display cartridges |
| **Backup power?** | Fit battery and DC output cartridges |
| **A bit of everything?** | Mix them, as far as power and cooling allow |

| AI computer | Trading desk |
|---|---|
| ![Rear of a machine set up for AI](docs/images/readme/setup-ai.jpg) | ![Rear of a machine set up for trading](docs/images/readme/setup-trading.jpg) |
| Five AI cartridges, storage and a fast uplink | Precise time, fibre, screens, AI, storage and battery |

| NAS | Router |
|---|---|
| ![Rear of a machine set up as a NAS](docs/images/readme/setup-nas.jpg) | ![Rear of a machine set up as a router](docs/images/readme/setup-router.jpg) |
| Six storage cartridges, fibre and Ethernet | Ten Ethernet ports, fibre, a fast uplink and Wi-Fi |

| Backup power | |
|---|---|
| ![Rear of a machine set up for backup power](docs/images/readme/setup-power.jpg) | Five battery cartridges and six DC outputs. In a power cut, nearby machines get time to save their work and shut down safely |

### Need more? Add a machine on top

Every machine in a tower can be configured the same way, but using the four compute machines for storage or routing would waste them. So they stay on compute, and another machine goes on top for the extra job.

![A tower of four compute machines with a fifth machine on top, set up as a NAS and joined by a short fibre cable](docs/images/readme/tower-plus.jpg)

Here a NAS sits on top of a four-machine tower. The spine joins the four compute machines, and the NAS connects with a short fibre cable. A router or a backup power unit can be added the same way.

### The cartridges

![Twelve Droomberg cartridges in a row, each with its name](docs/images/readme/cartridges.jpg)

The cartridges are custom parts designed for these bays:

| Cartridge | What it adds |
|---|---|
| **Ethernet** | Two network ports |
| **Fibre** | Two fibre modules |
| **Fast uplink** | One high-speed port to a switch or another rack |
| **Wi-Fi** | Two antennas for wireless access |
| **USB-C** | Two ports for accessories |
| **Display** | HDMI and USB-C for desk monitors |
| **Storage** | One solid-state drive that pulls out by its handle |
| **AI** | One small AI processor with its own air vent |
| **Blink cable** | Four PCIe lanes out to an external graphics card in its own powered dock |
| **Precise time** | Satellite clock and timing signals, for accurate trade timestamps |
| **Battery** | Short backup power |
| **DC in** | Higher-power input for setups that need more than USB-C |
| **DC out** | Two outputs that power other machines |

### Blink: the slot behind every cartridge

Blink, short for **b**ay **link**, is the planned Droomberg cartridge slot. It takes PCIe straight from the main board to a chip soldered on the cartridge. There is no standard PCIe card or M.2 stick inside.

```text
  Main processor -> PCIe switch -> [ Blink ]     -> storage, AI and other PCIe chips
  Main processor -> FPGA        -> [ Blink Net ] -> fibre, fast uplink, trading network
  Power cartridge               -> [ Blink Power ] -> main board
```

| Slot | Where | Carries |
|---|---|---|
| **Blink** | General bays, including the link | Four high-speed lanes, clock, reset, control bus and power |
| **Blink Net** | Network bays | Fast network lanes from the FPGA, so trading traffic always passes the risk checks |
| **Blink Power** | Bay 1 only | Main power input, through heavier contacts |

The signals stay standard PCIe, so existing chips and drivers can be used. The slot, pin order, shape and latch are Droomberg's own. Each type has its own key, so a cartridge cannot go into the wrong kind of slot.

When a cartridge is pushed in:

1. Ground connects first, then a small standby supply.
2. The machine reads the cartridge's identity and checks that it is genuine.
3. Main power turns on through a current-limited switch.
4. The data lanes turn on last, with access only to the memory that cartridge needs.

A separate hardware line can switch off a bad cartridge without waiting for software.

The first prototype will use an existing high-speed connector with the Blink pin order. Custom contacts come later, once the signals have been measured.

## The idea

Human traders and AI models share the same desk. Each can trade alone, or they can work together:

| Who trades | How it works |
|---|---|
| **People** | See markets, news and positions, and place their own orders, with or without help from the AI |
| **AI models** | Trade by themselves, alone or as a group with roles such as research, trading and risk |
| **Both together** | The AI suggests and a person decides, or a person sets the goal and the AI carries it out |

People set the limits and can stop everything. Every order, human or AI, passes the same risk checks.

Because the AI runs locally, a team's strategies and research do not have to leave its own machines. When it is not trading, the same hardware can run other local AI work.

## One pool of compute

| Idea | How it works |
|---|---|
| **Parallel compute** | Every machine serves several traders side by side, human and AI |
| **Shared by all traders** | Any trader's work can run on any machine that has room |
| **Scales by stacking** | A new machine joins through the link and adds its compute to the pool |
| **Local first** | The AI runs on the machines themselves, not on a remote service |

Each front screen shows what that machine is doing: the traders it is serving, human or AI, how much compute each one is using, and whether orders are live or blocked. The numbers on the screens in these pictures are examples, not measurements.

The screens only display. They are isolated from the risk path, so a frozen screen cannot affect order blocking.

## Trading inside limits

Human and AI traders can both send orders, but only inside set limits. A separate hardware check has the last word, because people and AI both make mistakes.

```text
  Human and AI traders  ->  FPGA risk checks  ->  order gate  ->  exchange
                                                      ^
                                                 kill switch
```

- Every order takes this path. There is no route around it.
- Limits apply to each trader and to the whole tower.
- The AI cannot change its own limits, reopen the gate or override a kill.
- People and AI decide what to trade. Both are far slower than the FPGA, so they stay out of the fastest path.

| Front | Side |
|---|---|
| ![One machine from the front](docs/images/readme/unit-front.jpg) | ![One machine from the side, with its open-cell vent](docs/images/readme/unit-side.jpg) |

Air passes through open-cell metal windows in the side walls, so dust does not settle into vents on top. In the current model each machine is 230 × 230 × 65 mm.

## Swap a cartridge, not the machine

![Rear of the tower: one spine joins all four machines, and each machine has its own fibre, network and power cables](docs/images/readme/tower-rear.jpg)

Connectors wear out, break and can be tampered with. Here every rear connector sits in a removable cartridge, so a damaged or suspect one can be replaced without replacing the machine.

Each machine has ten bays. This is the standard set:

| Bay | Fitted with |
|---|---|
| 1 | Power input. The cartridge pulls out and can be replaced like any other, but this slot has its own shape and heavier contacts, so only a power input cartridge fits |
| 2 | Ethernet |
| 3 | Two USB-C ports |
| 4 | Fibre |
| 5 to 9 | Free, closed with pull-out covers |
| 10 | The link: one permanent spine with flexible sections, inserted into all four machines in a single push. Closed with a cover when a machine is used alone. It carries signals, not main power, so it can use any bay from 2 to 10, as long as it is the same bay in every machine |

Bays are counted from the power side, which is on the right when seen from behind. The standard power input is USB-C.

![Rear of one machine with its cartridges inserted](docs/images/readme/unit-rear.jpg)

## Inside

| Part | Role |
|---|---|
| **Main compute** | Runs the traders' tools and the AI models in parallel and shares work between machines over the link |
| **Reflex side (FPGA)** | Pre-trade risk checks, order gate, kill latch, latency timestamps |
| **Control side (microcontroller)** | Manages power and health, talks to the host and the FPGA |
| **Visual side (separate processor)** | Drives the screens. It can fail without affecting risk control |
| **Power** | Multi-rail supply with sequencing, monitoring and fault logging, built on Infineon power devices |

The tower runs the AI, control and monitoring. The time-critical trading path belongs in a rack close to the exchange, because distance alone makes a desk too slow.

```text
  Desk                                     Rack near the exchange
  +-----------------------------+          +---------------------------+
  | Droomberg: people and AI    |          | FPGA                      |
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

- **How a kill is triggered.** Every screen shows whether orders are live or blocked. The physical control that triggers it, and its direct wiring to the FPGA, still has to be designed.
- **A kill from the desk.** How a kill reaches the rack quickly and safely when the two are far apart.
- **The cancel path.** How resting orders are cancelled once the optical transmitter is off.
- **Power input.** Whether one USB-C port, which can carry 240 W at most, is enough for a machine running AI for several traders.
- **Who may enable live orders.** The method for confirming the operator before orders go live.
- **Trusting a cartridge.** Swapping one removes a bad part, but the machine also has to detect and isolate it.
- **Blink slot types.** Which of bays 2 to 10 are Blink and which are Blink Net, and how the display cartridge gets its picture signal, which does not travel over PCIe.
- **Blink power.** Whether every slot needs heavier contacts, so that battery and DC output cartridges can work in any free bay.
- **Blink cable.** How long the cable can be at full speed, and whether a graphics card can be unplugged safely while the machine is on. The first prototype will use standard OCuLink parts, which already carry PCIe over a cable.
- **Sharing PCIe.** The processor has too few lanes to give every bay its own full-speed path, so some bays must share through the switch.
- **Cartridge limits.** How much power, heat and data speed one bay can handle. This decides how many AI, storage or battery cartridges fit in one machine.
- **Main processor.** Which existing chip runs the AI, the trading tools and PC games. The choice follows from measuring how much memory and speed each AI trader needs.
- **Market data.** Which data and news sources can replace a commercial terminal, and what their licences allow. The first version uses free or recorded data.
- **Switching uses.** How a machine changes safely between trading and other AI work, so that the two never run side by side.
- **Sharing the pool.** How work is divided fairly, and what happens to a trader's running work when a machine fails.
- **Keeping teams separate.** How one team's strategies and positions stay hidden from other teams on the same tower.
- **Link and scale.** The link's speed through one Blink slot, and how a tower grows past the four machines that one spine joins.

## Power

Infineon is the chosen vendor for the main power devices. Each part will be selected against written requirements: voltage, load current, ripple, transient response, efficiency, temperature, protection and availability.

Planned work:

- Power budget for every rail, with margins
- Power-up and power-down sequencing for the FPGA
- Input protection: overvoltage, surge, inrush, overcurrent and reverse current
- Voltage, current and temperature monitoring, with fault logging
- Bench tests: ripple, load steps, efficiency and thermal behaviour

## Build plan

The trading desk software comes first, because it shows what the hardware must deliver. Then come firmware, the HAL and the chip logic. Firmware is developed against a simulated chip, so it can be tested before any hardware exists.

| Phase | Work | Done when |
|---|---|---|
| **1. Trading desk and requirements** | Human and AI traders on recorded market data. System requirements, fault list, interfaces, register map | The number of traders one machine can serve is measured, and every requirement has a planned test |
| **2. Firmware** | Kill status and reset requests, state machine, health monitoring, logging | Passes all tests against the simulated chip, including injected faults |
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
| [`desk/`](desk/) | 1 | The trading desk for human and AI traders: screens, AI roles, rules, test data and results. |
| [`firmware/`](firmware/) | 2 | Kill status and reset requests, state machine, health monitoring and fault logging. |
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

- Blink signal quality and error rate at full speed, and after repeated cartridge swaps
- Human and AI traders per machine, and how response time changes as more are added
- Trading results on recorded data, including losses and compared with simply holding the market
- Time from kill-switch edge to order gate closed
- Time from kill-switch edge to optical transmitter off
- Delay added by the risk checks
- How throughput changes from one machine to four
- Behaviour with the host crashed, firmware hung, link lost and power removed
- Temperature of each machine alone and inside the full stack
- Power rail ripple, load response and temperature

## Main risks

| Risk | Response |
|---|---|
| Scope is too large for one person | Build in phases, each with its own working result. Use an existing AI processor |
| The AI traders do not make good decisions | Test on recorded data, publish the losses too, and promise no profit |
| Commercial terminals have far more data | Start with free and recorded sources, and focus on local AI |
| High-speed PCB layout is difficult | Prove the logic on a development board before designing one |
| The AI makes a bad decision | Hardware limits on every order, simulated trading only, and a kill that the AI cannot override |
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

NVIDIA is a trademark of NVIDIA Corporation. Droomberg is not affiliated with or endorsed by NVIDIA.

© 2026 Kartik Rao. All rights reserved.
