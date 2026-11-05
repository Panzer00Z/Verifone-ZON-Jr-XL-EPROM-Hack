<div align="center">

# Z80 Credit Card Terminal Teardown

**Taking a vintage Zilog Z80 payment terminal apart and replacing its CPU with modern hardware.**

<p>![Complete%20-%20replacement%20system%20drives%20the%20original%20display%20and%20keypad](https://img.shields.io/badge/Complete%20-%20replacement%20system%20drives%20the%20original%20display%20and%20keypad-1a7f37) &nbsp; ![Little%20Project](https://img.shields.io/badge/Little%20Project-0969da)</p>

<p>![Reverse%20Engineering](https://img.shields.io/badge/Reverse%20Engineering-0969da) ![Z80](https://img.shields.io/badge/Z80-0969da) ![Zilog](https://img.shields.io/badge/Zilog-0969da) ![Hardware%20Hacking](https://img.shields.io/badge/Hardware%20Hacking-0969da) ![Teardown](https://img.shields.io/badge/Teardown-0969da)</p>

<img src="photos/18-hello-world-on-original-display.jpg" width="880" alt="The terminal's original display showing output from the replacement system">

</div>

---

## At a glance

|  |  |
|---|---|
| **Category** | Little Project &middot; Reverse engineering and hardware replacement |
| **Started** | June 2021 |
| **Status** | Complete - replacement system drives the original display and keypad |
| **Core hardware** | Vintage Zilog Z80 payment terminal, modern microcontroller development board, solderless breadboard, ribbon harness |
| **Design tools** | Screwdriver and spudger, breadboarding, soldering, USB microscope lighting |
| **Scope** | Teardown, component identification, CPU replacement, re-implementation of the original firmware's role |

## Overview

A vintage payment terminal built around a Zilog Z80 processor. This project is a teardown: opening the terminal, identifying the processor and the display and keypad interfaces, removing the original CPU, and driving the original display and keypad from a modern development board instead.

The point was to understand the machine rather than to use it. Once the Z80 was identified and its role understood, the display and keypad were brought up independently of it - and the replacement system drove the original hardware through to the point where the original display was showing output from the new board.

The terminal itself is a closed, potted device from a specific era of payment hardware. Its processor is a Zilog Z80 in a DIP package, its display is a ZPM-branded character LCD, and the keypad is a silicone-membrane matrix.

### Goals

- Open the terminal without destroying it.
- Identify the processor and understand what the original design was doing.
- Bring the original display and keypad up independently of the original CPU.
- Replace the original processor with modern, workable hardware.

### Planning and design

Nothing was modified until the teardown was complete and the processor had been positively identified from its markings, so the machine's original behaviour could still be observed at each step.

The plan was then to keep the terminal's own display and keypad and replace only the computation, which means the interface had to be reverse-engineered from the board rather than guessed.

A ribbon harness was used to reach the terminal's internal connectors from the breadboard, so the terminal could stay intact and the new board could be worked on at the bench.

The replacement was built on a breadboard first, for exactly the same reason - it could be changed in seconds.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Keep the terminal's original display and keypad | Replacing the whole terminal with a modern screen would have proved nothing. Driving the original hardware is what demonstrates the interface was understood. |
| Replace the CPU rather than emulate it in place | Swapping the processor out tests the understanding of the board directly. |
| Breadboard the replacement | The whole point of the teardown was to keep learning, and a breadboard could be changed without a soldering iron. |
| Work under microscope lighting | The board is dense, and a lot of the identification depended on reading markings that are not visible under room light. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Zilog Z80 processor | Original CPU, DIP-28 | 1 |
| Payment terminal | Vintage Z80-based terminal with keypad and character display | 1 |
| Development board | Modern microcontroller with GPIO and USB | 1 |
| Ribbon cable harness | IDC connectors to the terminal's internal headers | 1 |
| Solderless breadboard | Prototype platform for the replacement | 1 |
| Resistors and jumpers | Interface conditioning | as needed |

### Build and testing

The full sequence: opening the case, identifying the processor, building the replacement on a breadboard, and bringing the original display back to life.

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/01-terminal-opened.jpg" width="93" alt="The opened terminal showing the main board with the module boards and the ribbon connectors"><br><sub>Terminal opened</sub></td>
<td width="3100%" align="center"><img src="photos/02-terminal-rear-interior.jpg" width="93" alt="The inside of the rear housing showing the main PCB, the coin cell and the speaker"><br><sub>Rear interior</sub></td>
<td width="3100%" align="center"><img src="photos/03-terminal-front.jpg" width="93" alt="The front of the terminal with the keypad, the card slot and the display"><br><sub>The terminal, front</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/04-z80-cpu-close-up.jpg" width="93" alt="Close-up of the Zilog Z80 processor removed from the board"><br><sub>The Z80 processor</sub></td>
<td width="3100%" align="center"><img src="photos/05-z80-in-hand.jpg" width="93" alt="The processor held between fingers with a paper label identifying it"><br><sub>Processor identified</sub></td>
<td width="3100%" align="center"><img src="photos/06-z80-in-hand-detail.jpg" width="93" alt="The processor in hand, showing the full markings"><br><sub>Processor markings</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/07-replacement-setup.jpg" width="93" alt="The development board and ribbon harness on the bench next to the terminal"><br><sub>Replacement setup</sub></td>
<td width="3100%" align="center"><img src="photos/08-bench-with-inspection-lighting.jpg" width="93" alt="The whole setup under blue inspection lighting"><br><sub>Bench under inspection lighting</sub></td>
<td width="3100%" align="center"><img src="photos/09-ribbon-harness-to-breadboard.jpg" width="93" alt="The ribbon harness running from the development board to the breadboard"><br><sub>Harness to the breadboard</sub></td>
</tr>
</table>
</div>

### Results

**What worked**

- The teardown went cleanly and the terminal stayed intact, which made every later step reversible.
- Identifying the Z80 from the chip markings gave a firm starting point - the datasheet then explained what the surrounding circuitry was for.
- Bringing the display and keypad up on their own, without the original CPU, confirmed the interface understanding before anything was replaced.
- The ribbon harness meant the terminal could stay closed while the new board was worked on at the bench.
- The replacement system drove the original display to the point where it was showing output from the new board.

**What did not work**

- The ribbon harness is bulky and fragile, and it was the source of most of the intermittent behaviour during the work.
- Working through a breadboard with many jumpers made intermittent faults hard to isolate.
- The microscope lighting was essential for reading the board, which made progress slow.
- The original processor remains a separate, documented part - it was removed for identification and kept, not destroyed.

**What I would change in the next iteration**

- Replace the breadboard and ribbon harness with a purpose-built adapter board so the setup is repeatable.
- Document the display and keypad interfaces properly, with pinouts and timings.
- Take the terminal apart far enough to understand the card interface as well.
- Produce a short write-up of the interface findings.
- Put the original processor back and confirm the terminal's original behaviour still works.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="3100%" align="center"><img src="photos/01-terminal-opened.jpg" width="93" alt="The opened terminal showing the main board with the module boards and the ribbon connectors"><br><sub>Terminal opened</sub></td>
<td width="3100%" align="center"><img src="photos/02-terminal-rear-interior.jpg" width="93" alt="The inside of the rear housing showing the main PCB, the coin cell and the speaker"><br><sub>Rear interior</sub></td>
<td width="3100%" align="center"><img src="photos/03-terminal-front.jpg" width="93" alt="The front of the terminal with the keypad, the card slot and the display"><br><sub>The terminal, front</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/04-z80-cpu-close-up.jpg" width="93" alt="Close-up of the Zilog Z80 processor removed from the board"><br><sub>The Z80 processor</sub></td>
<td width="3100%" align="center"><img src="photos/05-z80-in-hand.jpg" width="93" alt="The processor held between fingers with a paper label identifying it"><br><sub>Processor identified</sub></td>
<td width="3100%" align="center"><img src="photos/06-z80-in-hand-detail.jpg" width="93" alt="The processor in hand, showing the full markings"><br><sub>Processor markings</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/07-replacement-setup.jpg" width="93" alt="The development board and ribbon harness on the bench next to the terminal"><br><sub>Replacement setup</sub></td>
<td width="3100%" align="center"><img src="photos/08-bench-with-inspection-lighting.jpg" width="93" alt="The whole setup under blue inspection lighting"><br><sub>Bench under inspection lighting</sub></td>
<td width="3100%" align="center"><img src="photos/09-ribbon-harness-to-breadboard.jpg" width="93" alt="The ribbon harness running from the development board to the breadboard"><br><sub>Harness to the breadboard</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/10-harness-into-terminal.jpg" width="93" alt="The ribbon harness plugged into the terminal's internal connector"><br><sub>Harness into the terminal</sub></td>
<td width="3100%" align="center"><img src="photos/11-replacement-board-in-terminal.jpg" width="93" alt="Close-up of the development board mounted alongside the terminal with its status LED lit"><br><sub>Replacement board, close up</sub></td>
<td width="3100%" align="center"><img src="photos/12-display-driven.jpg" width="93" alt="The terminal's original display showing output, with the replacement board connected"><br><sub>Original display, driven</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/13-harness-and-breadboard-detail.jpg" width="93" alt="Detail of the ribbon harness and the breadboard"><br><sub>Harness and breadboard</sub></td>
<td width="3100%" align="center"><img src="photos/14-complete-setup.jpg" width="93" alt="The complete setup: development board, breadboard and terminal together"><br><sub>The complete setup</sub></td>
<td width="3100%" align="center"><img src="photos/15-terminal-running.jpg" width="93" alt="The terminal running its own routine on the original display"><br><sub>Terminal running</sub></td>
</tr>
<tr>
<td width="3100%" align="center"><img src="photos/16-setup-with-laptop.jpg" width="93" alt="The setup next to a laptop, with the replacement board connected to it"><br><sub>Setup with the laptop</sub></td>
<td width="3100%" align="center"><img src="photos/17-breadboard-and-board.jpg" width="93" alt="The breadboard and replacement board on their own"><br><sub>Breadboard and board</sub></td>
</tr>
</table>
</div>

### Credits and references

- The Zilog **Z80** processor documentation is the reference for the original design.
- The terminal and its processor remain the property of their original owners. This project is a teardown and a study of the hardware; no transaction data was captured and none of the findings are used for anything but understanding the machine.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
