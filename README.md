# STM32-WB55 Bluetooth — KiCad Hardware Design

**Author:** TOMAS NAVAS  
**Date:** 08/2026  
**Software:** KiCad  
**MCU:** STM32WB55CEU6  
**Communication:** Bluetooth Low Energy  
**Project Type:** Guided PCB Design / Hardware Design Practice

---

## 1. Project Overview

I started this project to learn the complete PCB design process in KiCad and get more comfortable understanding the hardware of STM32 boards instead of treating the microcontroller board as a black box.

The project follows Phil’s Lab’s STM32 Bluetooth Hardware Design tutorial (#127). Since this was my first complete embedded PCB project, I used the tutorial as a structured reference for schematic capture, footprint assignment, component placement, routing, ground planes, and fabrication output.

I did not want to only reproduce the board. Whenever I reached a section I did not understand, I paused and tried to understand what the circuit was doing, why the components were needed, and what design rules affected the PCB.

The final design includes:

- STM32WB55 microcontroller
- USB-C interface
- 3.3 V power regulation
- MCU decoupling
- 32 MHz and 32.768 kHz crystal circuits
- Bluetooth RF matching/filter network
- U.FL antenna connector
- SWD programming/debug interface
- Four-layer PCB layout
- Ground planes and vias
- Fabrication-ready Gerber files

---

## 2. Hardware Architecture

### Power and Decoupling

The STM32 power pins are connected to the 3.3 V rail and supported by local decoupling capacitors.

At first, this section confused me because the capacitors looked like they were connecting the supply rail directly to ground. I learned that they provide local energy during current spikes and help keep the MCU supply voltage stable.

This also helped me understand why decoupling capacitors should be placed physically close to the MCU power pins.

### Crystal Oscillators

The board uses both high-speed and low-speed crystals.

This was one of the least intuitive parts of the schematic for me, so I paused the tutorial and used an additional video explanation to build a mental model before going back to STM32 Application Note AN2867.

Instead of reading the entire document, I focused on the sections related to:

- Load capacitance
- Parasitic capacitance
- Crystal/component selection
- PCB placement guidelines

The biggest thing I learned was that the crystal is not simply a component that "outputs a frequency." It acts as a highly frequency-selective resonator inside an oscillator circuit.

### Bluetooth / RF Section

The RF path connects the STM32 Bluetooth output through a matching/filter network and then to a U.FL antenna connector.

### Programming Interface

The board includes SWD connections for programming and debugging.

---

## 3. PCB Design

The board was designed using a four-layer stackup:

- **F.Cu:** components and signal routing
- **In1.Cu:** ground plane
- **In2.Cu:** power/additional routing
- **B.Cu:** signal routing

During placement, I learned that not every component has the same priority. Components such as the decoupling capacitors, crystal circuits, and RF section need to be placed with their electrical paths in mind, while sections such as BOOT0 and the programming interface have more flexibility.

Some of the main placement priorities were keeping decoupling capacitors close to the MCU power pins, the crystal components close to their oscillator pins, the RF components close to the RF output and antenna connector, and the USB support circuitry near the USB-C connector.

When routing, I learned some good practices such as avoiding unnecessarily running unrelated signals close together and routing traces cleanly into pads rather than approaching them at awkward angles.

I also learned that copper on different layers can appear to overlap while still being electrically disconnected unless a via connects the layers.

---

## 4. Problems / Challenges

### Challenge 1: RF Filter Pin Mapping

While reviewing the RF section, I noticed that I had assigned the custom RF filter's footprint pinout incorrectly and reversed its input and output.

I revisited the earlier part of the video where the manufacturer datasheet was used to confirm the pinout, and then corrected both the schematic symbol and PCB footprint.

This was a good example of how iterative PCB design can be. Even though I was already deep into the layout phase, going back to the previous part of the tutorial helped me find where the mistake started and showed me a much simpler fix than trying to work around it later.

### Challenge 2: Custom Footprint Issues

While checking the custom footprint, KiCad reported that it was missing a courtyard.

I added an `F.CrtYd` boundary and also corrected an accidental silkscreen layer assignment on one of the pads.

This helped me better understand the difference between copper, silkscreen, fabrication, and courtyard layers.

### Challenge 3: DRC Cleanup

My first PCB Design Rules Check reported roughly **280 violations and 22 unconnected items**.

Instead of treating every DRC message as a separate problem, I started grouping them by cause. Most of the problems came from clearance issues, the board outline, USB-C pad connectivity, copper-zone connectivity, layer transitions, and missing vias.

This was probably the most useful debugging part of the project because many of the remaining issues were small layout mistakes that differed from Phil's board, so I had to trace them down myself.

One of the final issues involved two GND tracks that appeared to connect visually, but one was on `F.Cu` and the other was on `In1.Cu`. Adding the required via completed the connection.

After debugging, the final board reached:

**0 violations / 0 unconnected items**

---

## 5. What I Learned

Through this project I became more comfortable with:

- KiCad schematic capture
- Reading larger embedded schematics
- STM32 support circuitry
- Power decoupling
- Crystal oscillators and load capacitance
- STM32 datasheets and application notes
- PCB placement and routing
- Four-layer PCB design
- Ground planes and vias
- RF matching/filter networks
- Custom symbols and footprints
- ERC and DRC debugging
- PCB connectivity debugging

The biggest takeaway for me was that a correct schematic is only half of the process. Symbol pins, footprint pads, vias, clearances, and physical placement also have to be right for the PCB to work how you intend it to.

The tutorial also helped me understand a lot of the decisions Phil made throughout the design because he explained the reasoning behind them instead of only showing what to click.

---

## 6. Verification

Before finishing the board, I ran ERC on the schematic and DRC on the routed PCB, then worked through the remaining connectivity and clearance issues until the design was clean.

**Final DRC: 0 violations / 0 unconnected items**

After that, I generated the Gerber and drill files for fabrication.

---

## 7. Tutorial Credit

The base circuit architecture and PCB design are based on Phil's Lab's:

**KiCad 7 STM32 Bluetooth Hardware Design — Phil's Lab #127**

This is a guided learning project, not a fully original PCB design.

I used the tutorial to learn the complete KiCad workflow while spending additional time understanding and verifying areas I was unfamiliar with using manufacturer datasheets and STM32 documentation.

---

## Project Status

- [x] Schematic capture
- [x] Footprint assignment
- [x] ERC
- [x] Four-layer PCB setup
- [x] Component placement
- [x] PCB routing
- [x] Custom RF filter symbol/footprint
- [x] DRC
- [x] 3D review
- [x] Fabrication files

**Current Version:** V1.1 — PCB Layout / Fabrication Files Complete
