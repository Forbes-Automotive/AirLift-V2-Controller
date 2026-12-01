# AirLift Controller: Installation & Assembly Manual

The AirLift Controller sits in the wire between an **AirLift V2 handheld controller** and its **air-management manifold**. Normally it just passes the traffic straight through, so the handheld works exactly as before. When you ask it to, it takes over for a moment and sends a preset or a corner move to the manifold itself: from your phone, when the ignition goes off (automatic air-out), or when you double-press the key fob. It also reads the car's CAN bus to know when the car is awake. This manual takes you from the board to a working install: every pin, making up the plug, wiring it into the car and the AirLift system, and setting it up over WiFi.

It covers firmware **2.13** on both boards it runs on, which are the same boards as the MFSW Controller: the **DevKit board** (ESP32 DevKit V1 on headers) and the **S3 board** (ESP32-S3 module soldered down, USB-C). They wire up the same way; the one difference at the plug is pin 12.

<!-- github-only -->
> [!TIP]
> A print-ready copy of this manual is in this folder: **[AirLift-Controller-Installation-Manual.pdf](AirLift-Controller-Installation-Manual.pdf)**.
<!-- /github-only -->

## Contents

<!-- toc -->
- [Before You Start](#before-you-start)
  - [What You Need](#what-you-need)
  - [Tools You'll Need](#tools-youll-need)
  - [The Order of Work](#the-order-of-work)
- [How It Goes Together](#how-it-goes-together)
- [Plugs & Pins](#plugs--pins)
  - [Main Plug (12-way)](#main-plug-12-way)
  - [Jumpers](#jumpers)
- [Making Up the Plug](#making-up-the-plug)
  - [The Loom, Cavity by Cavity](#the-loom-cavity-by-cavity)
  - [Building the Plug](#building-the-plug)
- [Wiring It In](#wiring-it-in)
  - [Good Practice](#good-practice)
  - [Power and Ground](#power-and-ground)
  - [The AirLift Handheld Lead](#the-airlift-handheld-lead)
  - [Vehicle CAN](#vehicle-can)
  - [Optional Ignition Sense](#optional-ignition-sense)
- [First Power-Up & Setup](#first-power-up--setup)
  - [Connect to the AirLift Controller](#connect-to-the-airlift-controller)
  - [Check the Wiring First](#check-the-wiring-first)
  - [Settings, Card by Card](#settings-card-by-card)
  - [Presets](#presets)
- [Final Checks](#final-checks)
- [Firmware Updates](#firmware-updates)
- [Troubleshooting](#troubleshooting)
- [Specifications](#specifications)
- [Support](#support)
- [Disclaimer](#disclaimer)
<!-- /toc -->

## Before You Start

### What You Need

| Part | Notes |
|---|---|
| AirLift Controller board | The MFSW Controller board running the AirLift firmware |
| 12-way JAE MX23A plug and contacts | Made up into a loom: see [Making Up the Plug](#making-up-the-plug) |
| Wire | 0.5 mm² for signals, 1.25 mm² for power, ground and the handheld feed |
| Fuse holder and 3 A fuse | For the permanent 12 V feed |

### Tools You'll Need

- JAE CT170-14B-MX23 crimper (or a ready-made plug), wire strippers
- Solder or good crimp splices, heat-shrink, cable ties
- A multimeter, to find permanent 12 V, ground and the AirLift data and power wires
- A phone or laptop with WiFi, for setup

### The Order of Work

1. Set the jumpers on the board.
2. Make up the 12-way plug and loom.
3. Wire in power, ground and CAN, then splice into the AirLift handheld lead.
4. Power up, check the bus health, then set up over WiFi.
5. Test every automatic action with the car safely supported.

> [!WARNING]
> The AirLift Controller can raise and lower the car on its own (air-out at ignition off, fob actions). Keep everyone clear of the car and the wheels while you test it, and never work under a car held up only by its air suspension.

## How It Goes Together

The handheld and the manifold talk over a single-wire bus (LIN, 9600 baud). The AirLift Controller cuts into that wire and has a side on each half:

| Side | Plug pin | What it does |
|---|---|---|
| **LIN 1**: handheld | 3 | Listens to the handheld (the bus master) and passes everything on |
| **LIN 2**: manifold | 4 | Passes the traffic on to the manifold, and the replies back. When a command is queued it drives the manifold itself, then hands back |
| **Handheld power** | 10 | A 5 A high-side output that powers the handheld while the car is awake and through an air-out, then switches it off |
| **Vehicle CAN** | 5, 6 | Ignition sensing (Powertrain CAN) **or** key-fob lock / unlock (Comfort CAN). Optional pressure broadcast |
| **Ignition sense** | 7 | Optional hard-wired ignition signal: instant, instead of waiting for the CAN bus to go quiet |

Because the handheld keeps polling at its own rate and the board only rewrites frames as they pass, the manifold always sees one steady master and never loses sync. Everything is set up from a phone over WiFi.

<p align="center"><img src="../Images/PCBOverview.png" width="400" alt="The DevKit board: the 12-way MX23A header on the left, the ESP32 DevKit on the right"></p>

## Plugs & Pins

The board has one connector: a **12-way JAE MX23A** header (MX23A12NF1). Every pin number in this manual is the board header's. Looking into the header on the board, the top row runs pin **1** (right) to **6** (left) and the bottom row pin **7** (right) to **12** (left):

<p align="center"><img src="../Images/PCBPinout.png" width="380" alt="Board header, looking into it: top row 1 (right) to 6 (left), bottom row 7 (right) to 12 (left)"></p>

### Main Plug (12-way)

![Main plug, JAE MX23A 12-way: 1 +12 V, 2 ground, 3 LIN 1 handheld, 4 LIN 2 manifold, 5 CAN High, 6 CAN Low, 7 ignition sense, 10 +12 V out to the handheld, 12 ground on the S3 board](../Images/manual/plug-main.svg)

| Pin | Signal | Connect to |
|---|---|---|
| 1 | +12 V in | **Permanent** 12 V, fused (see [Power](#power-and-ground)) |
| 2 | Ground | Chassis ground |
| 3 | LIN 1 | The **handheld's** data wire |
| 4 | LIN 2 | The **manifold's** data wire |
| 5 | CAN High | Vehicle CAN High (Powertrain or Comfort bus) |
| 6 | CAN Low | Vehicle CAN Low |
| 7 | Ignition sense | Optional: ignition-switched 12 V (12 V = ignition on) |
| 8 | Not used | Resistive output on the MFSW Controller, not used here |
| 9 | 5 V out | Not needed: leave empty |
| 10 | +12 V out | The **handheld's** +12 V supply (high-side, 5 A max) |
| 11 | Not used | |
| 12 | Ground | S3 board: a second ground. DevKit board: not connected |

### Jumpers

<p align="center"><img src="../Images/PCBJumpers.png" width="340" alt="The three jumpers: LIN2_MASTER, LIN1_MASTER and R_TERM1"></p>

| Jumper | What it does | Setting |
|---|---|---|
| **LIN1_MASTER** | Master pull-up on LIN 1 (handheld side) | **Off.** The handheld is the master on its own side. Fit it only for bench tests without the handheld |
| **LIN2_MASTER** | Master pull-up on LIN 2 (manifold side) | Fit it if the board has to provide the master pull-up on the manifold side; leave it off if the manifold side already has one |
| **R_TERM1** (R_TERM on the S3 board) | CAN termination resistor | **Off** when you tap into the car's CAN bus, which is already terminated. On only if the board is the only other device on a bench bus |

## Making Up the Plug

### The Loom, Cavity by Cavity

| Cavity | Signal | Wire | Goes to in the car |
|---|---|---|---|
| 1 | +12 V in | 1.25 mm² | Permanent 12 V through a 3 A fuse |
| 2 | Ground | 1.25 mm² | Chassis ground point |
| 3 | LIN 1 | 0.5 mm² | Handheld side of the cut data wire (white) |
| 4 | LIN 2 | 0.5 mm² | Manifold side of the cut data wire (white) |
| 5 | CAN High | 0.5 mm², twisted with 6 | Vehicle CAN High |
| 6 | CAN Low | 0.5 mm², twisted with 5 | Vehicle CAN Low |
| 7 | Ignition sense | 0.5 mm² | Ignition-switched 12 V (optional) |
| 10 | +12 V out | 1.25 mm² | Handheld +12 V supply (red), handheld end |
| 12 | Ground (S3 board) | 1.25 mm² | Chassis ground (optional second ground) |

Cavities 8, 9 and 11 stay empty. The cavity numbers are the board header's.

### Building the Plug

<!-- shared:mx23a-plugs -->
The AirLift Controller plugs into the car through a **JAE MX23A** sealed automotive connector (12 ways): the plug on your loom latches onto the header on the board. If your module came with a harness, this plug is already made up. If you're building your own loom (or extending one), this is how it's made.

#### What You Need

| Item | Part | Notes |
|---|---|---|
| Plug housing | JAE MX23A12 receptacle (cable side) | Comes with its orange **front cap** (the retainer that locks the contacts in) |
| Contacts | JAE **M23S05K351** female crimp contact, tin plated | One per wire. Takes 0.5 to 1.25 mm² (20 to 16 AWG) wire |
| Crimp tool | JAE **CT170-14B-MX23** hand crimper ("the MX crimper") | Ratcheting, two crimp sizes on one reversible crimper |
| Wire | Thin-wall automotive wire (AVSS / FLRY-B), 0.5 to 1.25 mm² | 0.5 mm² for signals and CAN, 0.85 to 1.25 mm² for the main power and ground |
| Wire strippers, small flat screwdriver or pick, multimeter | | The screwdriver is only for undoing a mistake |

#### Wire Sizes and the Crimper

The crimper has two crimp sizes, one on each end of the crimper block. The wire size is printed on the front of the block: the end marked **0.5 / 0.85** does 0.5 and 0.85 mm² wire, the end marked **1.25** does 1.25 mm². To change over, pull out the yellow retaining pin, turn the block over so the size you want faces down, line up the marks on the two halves, and push the pin back in.

| Wire | Insulation OD | Strip length | Crimper end | Crimp height (JAE spec) |
|---|---|---|---|---|
| 0.5 mm² (20 AWG) | about 1.6 mm | 3.7 to 4.3 mm | 0.5 / 0.85 | 1.075 to 1.175 mm |
| 0.85 mm² (18 AWG) | about 1.8 mm | 3.7 to 4.3 mm | 0.5 / 0.85 | 1.125 to 1.225 mm |
| 1.25 mm² (16 AWG) | about 2.1 mm | 3.7 to 4.3 mm | 1.25 | 1.225 to 1.325 mm |

> [!NOTE]
> The tool needs a firm squeeze (about 300 N) and only releases once the crimp is complete. Don't force the handles open half way: squeeze until the ratchet lets go.

#### Step 1: Strip the Wire

![A good crimp: strip length, wire barrel, insulation barrel and bell-mouth](../Images/manual/mx23a-crimp-anatomy.svg)

1. Strip **4 mm** of insulation (3.7 to 4.3 mm). Use a proper stripper so no strands are nicked or cut.
2. Keep the strands straight and together: give them a light twist if they've splayed. Throw away any end with cut or damaged strands and strip it again.

![Wire preparation: splayed, cut or nicked strands are rejects](../Images/manual/mx23a-wire-prep.svg)

#### Step 2: Crimp the Contact

1. Open the handles fully (if they won't open, squeeze until the ratchet releases).
2. Push the contact in from the front of the tool along the terminal guide, open barrels facing up into the crimper, until its tip stops.
3. Lay the stripped wire into the contact so that **the end of the insulation sits in the gap between the two barrels**: bare strands in the front (wire) barrel, insulation in the rear (insulation) barrel. The tool has no wire stop, so line it up by eye.
4. Hold the wire and contact still and squeeze the handles steadily until the ratchet releases. The crimp is done.
5. Open the handles and slide the crimped contact out.

#### Step 3: Check Every Crimp

A good crimp has all of these:

- the strand tips just poke out of the front of the wire barrel
- no insulation inside the wire barrel, and no loose strands between the two barrels
- the insulation barrel is wrapped round the insulation
- a small flare (bell-mouth) at the back edge of the wire barrel
- it passes a firm tug: the wire must not move in the contact

If one isn't right, cut it off and start again with a new contact. Contacts are single use.

#### Step 4: Fit the Contacts into the Plug

![MX23A plug: strip, crimp, insert until it clicks and tug, then push the front cap home](../Images/manual/mx23a-assembly.svg)

1. Work from the pinout table in this manual, which is numbered from the board's header. The cavity numbers are moulded on the plug housing: match them to the header, not by counting.
2. Keep the orange front cap **off** the housing for now. Push each contact in **from the wire side**, the same way up as the others, until it clicks into place.
3. Give each wire a gentle tug. A contact that pulls back out wasn't fully home: push it in again.
4. When every wire is in, fit the front cap last and push it fully home: it locks every contact in place. It only goes all the way when every contact is fully seated, so if it won't go, one of them isn't.
5. Check each pin end to end with a multimeter (continuity from the plug cavity to the far end of its wire) before plugging into the module.

> [!TIP]
> Wrong cavity? Take the front cap off, then lift the contact's locking latch through the front of the cavity with a fine pick and draw the wire out from the back. Use a new contact if the old one has been bent.

#### Step 5: Plug In

Push the plug straight onto the header on the board until the latch clicks over. To unplug, press the latch and pull the **plug**, never the wires.
<!-- /shared:mx23a-plugs -->

## Wiring It In

### Good Practice

<!-- shared:wiring-practice -->
- **Disconnect the battery** before you cut into or splice any wiring, and reconnect it last.
- **Fuse the feed.** Take power through a fuse (a 3 A fuse is plenty) as close as possible to where you tap into the supply.
- **Use the right supply.** The AirLift Controller wants a **permanent (battery) 12 V** feed on pin 1, so it can air the car out after the ignition goes off and react to the key fob while the car is parked. It powers the AirLift handheld itself, from pin 10.
- **Good grounds.** Use a clean, bare-metal chassis point or the car's own ground at the cluster / ECU. A poor ground is the most common cause of odd readings.
- **Splice properly.** Solder and heat-shrink, or use good-quality crimp splices. Avoid scotch-locks / T-taps: they work loose.
- **Route it safely.** Keep the loom away from ignition HT leads, coils, hot or moving parts, and tie it to existing looms. Use grommets wherever it passes through metal.
- **CAN wires.** Where there are CAN High / CAN Low wires, keep them twisted together as a pair all the way.
<!-- /shared:wiring-practice -->

### Power and Ground

1. **Ground** (pin 2) to a good chassis ground. On the S3 board, pin 12 can carry a second ground.
2. **+12 V** (pin 1) to a **permanent** 12 V feed, through a 3 A fuse.

> [!IMPORTANT]
> Use a permanent feed, not ignition-switched 12 V. The board has to stay alive after the ignition goes off to air the car out, and while the car is parked to see the key fob. It turns its WiFi off and slows down when nobody is connected, but it is never fully off: parked, with the ESP32 asleep, it draws about **20 mA**. If the car will be left for weeks, keep the battery on a conditioner.

### The AirLift Handheld Lead

The AirLift Controller goes into the lead between the handheld and the manifold. The lead has three wires:

| Wire | What it is |
|---|---|
| **White** | Data (the LIN bus) |
| **Red** | +12 V to the handheld |
| **Black** | Ground |

Check them with a meter before you cut anything.

1. **Cut the white data wire.** The handheld end goes to **pin 3** (LIN 1), the manifold end to **pin 4** (LIN 2).
2. **Cut the red +12 V wire.** The handheld end goes to **pin 10**. Insulate the other end (the old supply) properly.
3. **Leave the black ground joined** between the handheld, the manifold and the AirLift Controller (all to the same ground).

> [!TIP]
> If you get LIN 1 and LIN 2 the wrong way round, the firmware spots it and swaps the roles itself (**Diagnostics → Bus Health → Wiring** shows **Reversed (auto-corrected)**). It's still worth getting it right.

### Vehicle CAN

1. **CAN High** (pin 5) and **CAN Low** (pin 6) to the car's CAN bus, as a twisted pair. Which bus depends on what you want:

   | Bus | Speed | Gives you |
   |---|---|---|
   | **Powertrain CAN** (default) | 500 kbit/s | Ignition sensing from the bus going quiet, so **automatic air-out** when the car is switched off |
   | **Comfort CAN** | 100 kbit/s | **Key-fob actions**: double unlock to air up, double lock to air down (VW PQ frame IDs) |

   The board listens to one bus at a time. On Comfort CAN the automatic air-out isn't used.

2. Remove the **R_TERM1** jumper: the car's bus is already terminated.

### Optional Ignition Sense

1. For an instant ignition signal (instead of waiting for the CAN bus to go quiet), run **pin 7** to an ignition-switched 12 V feed and tick **Ignition monitoring via aux input** in setup. The board then waits a 10 s buffer after the ignition goes off before airing out, so a stall or crank doesn't dump the bags.

Then tidy and secure the loom, keeping the board somewhere dry and away from heat.

## First Power-Up & Setup

### Connect to the AirLift Controller

1. Connect the battery and turn the ignition on. The handheld should power up and work as normal: the board passes its traffic straight through to the manifold until you send a command.
2. On your phone, join the WiFi network **AirLift-V2 Controller** (open, no password).
3. Open **192.168.1.1** (or **airlift.local**) in the browser.
4. The header shows the firmware version and two badges, **Ignition** and **Controller** (handheld power).

Settings are saved automatically. One minute after the last phone disconnects the WiFi turns off; it comes back on the next burst of CAN traffic, or with an ignition off and on.

### Check the Wiring First

Go to **Diagnostics → Bus Health**. With the handheld on, both **Handheld bus** and **Manifold bus** should show **Healthy**, and **Wiring** should show **Normal**. **No traffic** on one side means that data wire isn't connected. The **Overview** tab should show live pressures for all four corners and the tank.

<p align="center">
  <img src="../Images/ui-overview.png" alt="Overview: live corner and tank pressures, compressor, mode and the corner controls" width="220">
</p>

### Settings, Card by Card

| Card | What to do |
|---|---|
| **Display** | Tick **Show pressures in bar** if you prefer bar to PSI |
| **Mode** | Leave **Pass-Through Mode** **off** (the default) for normal use. On, it's a pure relay for fault-finding: no commands, no air-out |
| **Automatic Air-Out** | Runs when the car is seen to switch off (see **CAN Sleep Thresholds**, below). Tick **Air Out on Ignition Off** and pick the **Air-down target**: a preset, or **Manual** with front and rear PSI. Tick **Ignition monitoring via aux input** only if you wired pin 7 |
| **Fob Double Press Actions** | Comfort CAN only. **Double unlock: air up** to a chosen target, **Double lock: air down**. The **Controller boot delay** (5 s) gives the handheld time to start up before the command: raise it if the handheld shows a comms error |
| **CAN Sleep Thresholds** | When the board decides the car is asleep: the bus silent for longer than the **Silence timer** (10 s by default) **and** below the **Minimum frame rate** (50 fps). The live frame rate is shown next to them |
| **CAN Source** | **Use Powertrain CAN** or **Use Comfort CAN**, to match how you wired pins 5 and 6 |
| **CAN Broadcast** | Optional: sends the pressures onto the bus at about 10 Hz on the ID you set (default 0x520). Leave it off unless something on the bus uses it |

<p align="center">
  <img src="../Images/ui-fob.png" alt="Settings: Fob Double Press Actions" width="165">
  <img src="../Images/ui-can-sleep.png" alt="Settings: CAN Sleep Thresholds with the live frame rate" width="165">
  <img src="../Images/ui-can.png" alt="Settings: CAN Source and CAN Broadcast" width="165">
</p>

> [!NOTE]
> Switching **CAN Broadcast** on takes the board out of listen-only mode, so it transmits on the car's bus. Only do it on a bus where you know nothing else uses that ID.

### Presets

The board keeps 8 presets, each a front and a rear pressure. Tapping one on the **Overview** tab sends it to the manifold exactly as the handheld would. The quickest way to fill them is to copy the handheld's own presets:

1. **Presets → Learn from Controller.**
2. Press **Capture** on a slot, then press that preset on the handheld. Its target pressures land in that slot.
3. Repeat for each preset, then **Save to Presets**.

You can also type the pressures straight into the **Preset Editor** and press **Save Presets**. Set both to 0 to leave a slot empty.

<p align="center">
  <img src="../Images/ui-presets.png" alt="Presets: the editor with named slots and front / rear PSI" width="210">
  <img src="../Images/ui-learn.png" alt="Presets: learning presets from the handheld" width="210">
</p>

## Final Checks

With the car safely supported and everyone clear:

- [ ] Handheld works normally: manual corners and presets
- [ ] **Diagnostics → Bus Health**: handheld and manifold both Healthy, wiring normal
- [ ] Overview shows all four corners and the tank
- [ ] A preset sent from the phone runs, and the handheld shows no comms error afterwards
- [ ] Ignition off: the car airs out to your air-down target, then the handheld switches off (Powertrain CAN, Air Out on)
- [ ] Fob double unlock / double lock run their actions (Comfort CAN)
- [ ] CAN termination jumper off, loom secured, 3 A fuse fitted

## Firmware Updates

Updates are done over WiFi from the **OTA** tab, with the car parked:

- **Update from GitHub:** join the board to your home WiFi in the **Home WiFi (Bridge Mode)** card, put your phone on the same network, open the address the card shows, and press **Check for updates**. The page picks the right files for your board (DevKit or S3).
- **Update from Files:** download `littlefs.bin` and `firmware.bin` from the newest `Releases/V…` folder on GitHub (the `-S3` folder for the S3 board) and upload them, **Filesystem** first, then **Firmware**.

Settings and presets are kept through updates. If a filesystem update ever stops part-way, the board serves a recovery page at the same address with the same two uploads. USB is only needed for a first install, using the [Forbes Automotive Firmware Updater](https://forbes-automotive.com/pages/module-software-updater).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No WiFi network | WiFi has turned itself off after a minute idle | Turn the ignition off and on, then join within a minute |
| Handheld won't power up | No 12 V on pin 10, or the board thinks the car is asleep | Check pin 1 and the fuse; check **Ignition** in the header; check the CAN wiring and **CAN Sleep Thresholds** |
| Handheld bus or Manifold bus shows **No traffic** | That data wire isn't connected | Check pins 3 and 4 and the splices |
| **Wiring** shows Reversed | LIN 1 and LIN 2 swapped | Works as is, but swap pins 3 and 4 when you can |
| Handheld shows a comms error after a fob action | Command sent before the handheld finished starting up | Raise the **Controller boot delay** |
| Phone commands do nothing | **Pass-Through Mode** is on | Settings → Mode: turn it off |
| No air-out at ignition off | Air Out not ticked, Comfort CAN selected, or the bus never goes quiet | Tick **Air Out on Ignition Off**; use Powertrain CAN or the aux ignition input; check the live frame rate against the thresholds |
| Handheld stays powered with the car parked | The bus never drops below the thresholds | Raise the **Minimum frame rate** or shorten the **Silence timer**, using the live frame rate as a guide |
| Fob does nothing | Not on Comfort CAN, or the action is off | CAN Source → **Use Comfort CAN**; tick the fob actions; press the fob button twice within 5 s |
| Ignition badge always OFF | No CAN traffic seen | Check CAN High / Low aren't swapped, the right bus is selected, termination jumper off |

## Specifications

| Item | Value |
|---|---|
| Supply | 12 V nominal, permanent feed, 3 A fuse; about 20 mA parked (ESP32 asleep) |
| Handheld output | High-side +12 V, 5 A max (pin 10) |
| AirLift bus | Two LIN transceivers, 9600 baud 8N1: handheld side (LIN 1) and manifold side (LIN 2) |
| CAN | One bus: Powertrain 500 kbit/s or Comfort 100 kbit/s; listen-only unless CAN Broadcast or SavvyCAN transmit is on |
| Ignition input | Optional 12 V level input (pin 7), 12 V = ignition on |
| Presets | 8, front and rear PSI each |
| Controller | ESP32 DevKit V1 (DevKit board) or ESP32-S3-WROOM-1 (S3 board) |
| Connector | JAE MX23A 12-way (MX23A12NF1) |
| Setup | WiFi access point **AirLift-V2 Controller**, 192.168.1.1 / airlift.local |
| Power saving | WiFi off and CPU slowed 1 minute after the last phone disconnects; wakes on fresh CAN traffic |

## Support

<!-- shared:support -->
- **Firmware updates:** over WiFi from the module's **OTA** tab, or by USB from the [Forbes Automotive Firmware Updater](https://forbes-automotive.com/pages/module-software-updater) (Chrome or Edge on a computer).
- **Source code, releases and issues:** [Forbes-Automotive/AirLift-V2-Controller on GitHub](https://github.com/Forbes-Automotive/AirLift-V2-Controller)
- **Shop and contact:** [forbes-automotive.com](https://forbes-automotive.com)

When asking for help, include the firmware version (shown in the web interface header), your car, and a photo of the wiring at the module.
<!-- /shared:support -->

## Disclaimer

<!-- shared:disclaimer -->
Forbes Automotive is not responsible for any damage or loss to your vehicle or its contents during or after fitting the AirLift Controller. By using the product you confirm that you have read and understood this disclaimer and release Forbes Automotive from liability for any such damage or loss.

**Air suspension.** The AirLift Controller sends commands to your air-management manifold: presets, corner moves, automatic air-out and fob actions. Check every automatic action with the car safely supported before relying on it, and never work under a car held up only by its air suspension. The AirLift frame formats were worked out from captures of one AirLift V2 system: verify them on your own before trusting any injected command. Forbes Automotive accepts no responsibility for ride-height changes, damage to the suspension or any incident caused by an automatic or remote air action.

**Limitation of liability.** In no event shall Forbes Automotive be liable for any direct, indirect, incidental, consequential, special or punitive damages arising out of or in connection with the installation or use of the AirLift Controller, whether in contract, tort, strict liability or any other legal theory.

**Off-road use.** This product is intended for off-road and motorsport use only. It is your responsibility to check that your vehicle remains legal and roadworthy where you drive it.

**Warranty.** Forbes Automotive makes no warranties, express or implied, about the product, including any warranties of merchantability or fitness for a particular purpose. Your statutory rights are not affected.

**Open source.** The firmware and web interface are open source. If you change them, you take responsibility for what your changed version does.
<!-- /shared:disclaimer -->
