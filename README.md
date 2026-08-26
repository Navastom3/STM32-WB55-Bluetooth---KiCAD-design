# STM32-WB55-Bluetooth---KiCAD-design


**Author:** TOMAS NAVAS
**Date:** 08/2026
**Software:** KiCad
**MCU:** STM32
**Communication:** Bluetooth
**Project Type:** Guided PCB Design / Hardware Design Practice

---

## 1. Project Overview

I started this project to learn the PCB design process in KiCad and get more comfortable reading larger embedded hardware schematics.

The project follows Phil’s Lab’s STM32 Bluetooth tutorial (Phil’s Lab #127). I used it as a structured way to learn schematic design, component selection, footprint assignment, and PCB layout.

I didn’t want to just copy the schematic and move on. I wanted to understand what each circuit block was doing and why the components were there before starting the PCB layout.

The current version includes the completed schematic and footprint assignment. The next step is PCB placement and routing.

---

## 2. Current Progress

1. Built the complete STM32 schematic in KiCad.
2. Added the MCU power and decoupling circuitry.
3. Added the external crystal oscillator.
4. Added the Bluetooth communication section.
5. Added the programming and support circuitry.
6. Assigned footprints.
7. Ran ERC and resolved the relevant issues.
8. Prepared the project for PCB layout.

---

## 3. Hardware

### Main Components

* STM32 microcontroller
* Bluetooth RF module and antenna
* External crystal
* Crystal load capacitors
* Decoupling capacitors
* Voltage regulation and power circuitry
* Programming interface
* Supporting resistors and capacitors
* Connectors

---

## 4. Schematic Architecture

### STM32 Microcontroller

The STM32 is the main controller on the board.

This part of the schematic connects the MCU to power, the external clock, the Bluetooth module, and the programming interface.

Labelling, as well as separating the circuit in smaller functional blocks, helped me understand what each part was for instead of seeing the MCU as one big block.

### Power and Decoupling

The STM32 power pins are connected to the supply rail and supported by decoupling capacitors.

At first, this section confused me because the capacitors looked like they were just connecting the power rail directly to ground.

After looking into it more, I learned that the charge stored in the capacitors helps keep the supply voltage stable when the MCU switches quickly and draws short bursts of current. They also help reduce fast voltage spikes by absorbing transient charge and releasing it when needed.

This helped me understand why decoupling capacitors are placed close to MCU power pins.

### External Crystal Oscillator

The external crystal provides a clock source for the STM32.

The crystal is connected to the MCU oscillator pins along with load capacitors.

This was one of the parts of the schematic I understood least at first. I paused the tutorial and watched an Organic Chemistry Tutor video on crystal oscillators to get a more intuitive explanation before going back to the STM32 documentation.

I then spent more time going through STM32 AN2867 to understand how the crystal and capacitors work together and how the quartz crystal can be approximated electrically using resistors, capacitors, and inductors.

The main things I looked into were:

* Crystal load capacitance (STM32 AN2867, Section 3.3)
* Parasitic capacitance (STM32 AN2867, Sections 3.3 and 3.7)
* How the crystal behaves as a resonant circuit (STM32 AN2867, Section 1)
* Why component placement around the crystal matters (STM32 AN2867, Section 7.1)

I still consider oscillator design something I am learning, but I understand the purpose of the circuit much better now.

### Bluetooth Communication

The Bluetooth module allows the STM32 to communicate wirelessly with another device.

This section helped me understand how a communication module connects to a microcontroller through its power and signal connections.

It also gave me more practice tracing signals through a schematic instead of only working with individual components on a breadboard.
### Custom Symbol and 3D Model Assignment

The tutorial also included creating a custom KiCad symbol for the **DLF162500LT-5028A1 RF filter**, since the exact component was not already available in the default library being used.

Following this process helped me understand how a schematic symbol is connected to the actual component pinout instead of only relying on parts that already exist in KiCad.

I also assigned the corresponding footprint and imported a STEP model for the component so it could be represented correctly in the PCB 3D viewer.

This gave me some first experience with:

* Creating and saving a custom KiCad symbol
* Matching symbol pins to the component datasheet
* Assigning a footprint to a custom component
* Importing and assigning a STEP 3D model
* Understanding the connection between the schematic symbol, physical footprint, and 3D representation


### Programming Interface

The programming interface is used to upload firmware to the STM32 and debug the board during development.

This helped me understand what goes on under the hood for pins like BOOT0 and NRST, as well as where the JTAG interface connects to the MCU.

---

## 5. Design Decisions

### Decision 1: Follow a Guided Design First

**Reason:**

Since this is my first complete KiCad embedded hardware project, I decided to follow an existing design instead of trying to build a full PCB architecture from scratch.

Phil’s Lab gave me a structured reference and insight into the decisions made during the process while still letting me practice the full schematic and PCB workflow.

My goal was to understand the design instead of only reproducing it.

### Decision 2: Spend More Time on the Crystal Section

**Reason:**

The oscillator was one of the least intuitive parts of the schematic for me.

Instead of just copying the crystal and capacitors, I spent extra time using STM32 documentation and other explanations to understand what they were doing.

 I also used AI to help narrow down which parts of AN2867 were most relevant to what I was trying to understand, especially the sections on load capacitance, parasitic capacitance, the crystal’s resonant behavior, and PCB placement around the oscillator circuit. I then read those sections directly, took notes and used the ST documentation as the technical reference.

This also introduced me to things like parasitic capacitance and why physical placement matters around the crystal.

---
## Decision 3: Leave the SWD Connection Open Until Routing

Reason:

The ERC reported an unconnected wire in the SWD section. The tutorial explains that this connection is completed later during PCB layout using a via, so I intentionally left it open at the schematic stage instead of forcing a connection just to remove the warning.

This helped me understand that not every ERC warning necessarily means the design is wrong, as long as the reason for leaving it unresolved is understood and documented.
## 6. Problems / Challenges

### Challenge 1: Understanding the Crystal Oscillator

**Problem:**

At first, I knew the crystal provided the STM32 clock, but I didn’t understand what the load capacitors were doing or how the oscillator worked electrically.

**Solution:**

I paused the tutorial, watched another explanation of crystal oscillators, and then went back through the STM32 Application Note 2867 provided in the description.

This helped me understand how the crystal actually behaves in the circuit instead of seeing it as just another required component.

### Challenge 2: Understanding Decoupling Capacitors

**Problem:**

At first, the decoupling capacitors looked like they were simply connecting the power rail to ground.

**Solution:**

I looked into why decoupling capacitors are used and learned that they help provide local current and reduce fast voltage changes on the supply rail. 

I also used AI to reason through how this behavior affects the MCU during fast switching.

This made the power section of the schematic much easier to understand. 

### Challenge 3: ERC Warnings

**Problem:**

Some ERC warnings were not immediately obvious to me.

**Solution:**

Instead of automatically ignoring them, I checked what KiCad was detecting and whether it represented a real issue or an intentional connection.

This helped me understand how KiCad checks electrical connections.

---

## 7. What I Learned

Through this project I got more comfortable with:

* KiCad schematic capture
* Reading larger embedded schematics
* STM32 support circuitry
* Power decoupling
* Crystal oscillators
* Crystal load capacitance
* STM32 datasheets and application notes
* Communication module integration
* Footprint assignment
* ERC
* How schematic design connects to PCB layout

The biggest improvement for me was learning to look at a schematic as a set of smaller systems instead of just a page full of symbols.

---

## 8. Tutorial Credit

The base design and overall project structure are based on Phil’s Lab’s STM32 Bluetooth Hardware Design tutorial.

This is a guided learning project, not a fully original PCB design.

I used the tutorial to learn the KiCad workflow while spending extra time on the parts I did not understand, especially the crystal oscillator, decoupling, and how the schematic is organized.

---

## 9. Future Improvements

* Complete PCB component placement
* Route the PCB
* Add ground planes
* Review power and signal routing
* Keep crystal traces short
* Review decoupling capacitor placement
* Run DRC
* Generate fabrication files
* Review the board in KiCad’s 3D viewer
* Document routing decisions
* Eventually design a similar STM32 board with more independently chosen components and interfaces

---

## 10. Project Status

-[x] Schematic capture
-[x] Power circuitry
-[x] STM32 support circuitry
-[x] Crystal oscillator
-[x] Bluetooth communication
-[x] Footprint assignment
-[x] ERC **ERC status before PCB layout: Remaining issues match the tutorial workflow and are expected to be addressed during the layout/routing stage.
-[] PCB placement
-[] PCB routing
-[] DRC
-[] Fabrication files

**Current Version:** V1.0 — Schematic / Footprint Assignment Complete


