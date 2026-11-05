<div align="center">

# Verifone ZON Jr XL EPROM Hack

**Desolder, read, rewrite and refit the firmware EPROM in a Verifone ZON Jr XL payment terminal, then run custom messages on its own display.**

<p><img src="https://img.shields.io/badge/Complete%20-%20custom%20messages%20running%20on%20the%20original%20terminal-1a7f37" alt="Complete - custom messages running on the original terminal" height="20"></p>

<p><img src="https://img.shields.io/badge/Reverse%20Engineering-0969da" alt="Reverse Engineering" height="20"> <img src="https://img.shields.io/badge/Z80-0969da" alt="Z80" height="20"> <img src="https://img.shields.io/badge/Verifone-0969da" alt="Verifone" height="20"> <img src="https://img.shields.io/badge/EPROM-0969da" alt="EPROM" height="20"> <img src="https://img.shields.io/badge/Hardware%20Hacking-0969da" alt="Hardware Hacking" height="20"></p>

<img src="photos/18-hello-world-on-display.jpg" width="880" alt="The terminal's original display showing a second custom message from the modified firmware">

</div>

---

## At a glance

|  |  |
|---|---|
| **Focus** | Reverse engineering and firmware modification |
| **Started** | June 2021 |
| **Status** | Complete - custom messages running on the original terminal |
| **Core hardware** | Verifone ZON Jr XL payment terminal, Zilog Z80 CPU, firmware EPROM, 28-pin ZIF DIP socket, breadboarded EPROM programmer |
| **Design tools** | Screwdriver and spudger, desoldering, EPROM programmer, firmware image editor, breadboarding, microscope lighting |
| **Scope** | Teardown, EPROM identification and extraction, firmware read, modification, reprogram and refit |

## Overview

A Verifone ZON Jr XL credit card terminal, opened up. The machine runs a Zilog Z80 and keeps its firmware in a DIP-28 EPROM on the main board. The display, the keypad and the card reader all belong to the terminal itself, and the firmware is what drives them.

The work in this project is on that EPROM. I desoldered it from the board, read its contents, changed the firmware so the terminal would display my own messages, and wrote it back. The chip then went back into the circuit on a ZIF socket, so the next time it needed to be swapped it could be pulled out without touching a soldering iron.

The rig around it is deliberately simple: a breadboarded EPROM programmer, a rainbow ribbon harness that reaches the terminal's programming connector, and the terminal itself. Nothing here touches the payment network and no transaction data was captured - the point was to understand the firmware and then change it.

### Goals

- Open the terminal without destroying it.
- Find and positively identify the firmware EPROM.
- Read the firmware off the chip and get a modified version back onto it.
- Change the firmware so the terminal displays messages of my own.
- Refit the chip so it can be swapped again in future.

### Planning and design

Nothing was modified until the teardown was complete and the EPROM had been positively identified from its markings, so the terminal's original behaviour could still be observed at each step.

The EPROM was desoldered out of its footprint rather than lifted off a clip, because the socket position on the board was needed later.

A ZIF socket was soldered into the vacated footprint before the chip went back in, which turned a destructive step into a repeatable one.

The programmer was kept on a breadboard and reached the terminal through a ribbon harness, so the terminal could stay assembled while the firmware was worked on.

#### Design decisions

| Decision | Reasoning |
|---|---|
| Modify the firmware rather than replace the terminal's hardware | The terminal's own display, keypad and card reader are the interesting part. Changing the firmware keeps all of them and still proves the machine was understood. |
| Refit the EPROM on a ZIF socket | The chip can then be pulled and replaced without desoldering, which makes every later experiment cheap. |
| Keep the programmer on a breadboard | The work was iterative, and a breadboard could be changed between attempts without a soldering iron. |
| Work under microscope lighting | The board is dense, and much of the identification depended on reading markings that are not visible under room light. |

### Key components

| Component | Specification | Qty |
|---|---|---|
| Verifone ZON Jr XL | Payment terminal with keypad, display and card reader | 1 |
| Firmware EPROM | DIP-28, removed from the main board and reprogrammed | 1 |
| ZIF DIP socket | 28-pin, 2.54 mm pitch, so the EPROM can be swapped without desoldering | 1 |
| Zilog Z80 | The terminal's own processor, left in place | 1 |
| EPROM programmer | Breadboarded rig for reading and writing the chip | 1 |
| Ribbon cable harness | Rainbow IDC harness reaching the terminal's programming connector | 1 |
| Solderless breadboard | Prototype platform for the programmer | 1 |
| Desoldering braid | Chip removal | as needed |

### Software and tools

This is a reverse-engineering and rework job, so the tooling is about getting at a firmware chip safely and then editing what comes out of it.

| Tool | Category | What it was used for |
|---|---|---|
| Screwdriver and spudger | Assembly | Opening the terminal and freeing the display and its board without damaging the casing or the buttons. |
| Desoldering braid and hot air | Assembly | Getting the DIP-28 firmware EPROM out of its footprint, so a ZIF socket could take its place and the step became repeatable rather than destructive. |
| Soldering station | Assembly | Fitting the 28-pin ZIF socket into the vacated footprint. Doing this before the chip went back in is what made every later change a pull and a push. |
| EPROM programmer | Test and measurement | A breadboarded rig that reads the chip and writes it back, reaching the terminal through a ribbon harness so the terminal could stay assembled while the firmware was worked on. |
| Firmware image editor | Software | Editing the firmware image and comparing the original against the modified version. |
| Solderless breadboard and jumper wire | Assembly | The programmer's own platform, so it could be rewired between attempts without a soldering iron. |
| Microscope lighting | Test and measurement | Identifying the chip and reading its markings on a dense board - much of the identification depended on markings that are not visible under room light. |

### Build and testing

The full sequence: opening the terminal, identifying and pulling the EPROM, the programming rig, and the terminal running its own messages on its own display.

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/01-terminal-opened.jpg" width="280" alt="The opened terminal showing the main board with the reader modules and the ribbon connectors"><br><sub>Terminal opened</sub></td>
<td width="33%" align="center"><img src="photos/02-terminal-rear-interior.jpg" width="280" alt="The inside of the rear housing showing the main PCB, the coin cell and the speaker"><br><sub>Rear interior</sub></td>
<td width="33%" align="center"><img src="photos/03-terminal-front.jpg" width="280" alt="The front of the ZON Jr XL with the keypad and the display"><br><sub>The terminal, front</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/04-eprom-close-up.jpg" width="280" alt="Close-up of the firmware EPROM with its paper label, removed from the board"><br><sub>The EPROM</sub></td>
<td width="33%" align="center"><img src="photos/05-eprom-in-hand.jpg" width="280" alt="The EPROM held between fingers with its paper label identifying it"><br><sub>Chip identified</sub></td>
<td width="33%" align="center"><img src="photos/06-eprom-in-hand-detail.jpg" width="280" alt="The EPROM in hand, showing the full markings"><br><sub>Chip markings</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/07-programmer-setup.jpg" width="280" alt="The breadboarded programmer and the ribbon harness on the bench next to the terminal"><br><sub>Programming setup</sub></td>
<td width="33%" align="center"><img src="photos/08-bench-with-inspection-lighting.jpg" width="280" alt="The whole setup under blue inspection lighting"><br><sub>Bench under inspection lighting</sub></td>
<td width="33%" align="center"><img src="photos/09-harness-to-programmer.jpg" width="280" alt="The ribbon harness running from the terminal to the breadboarded programmer"><br><sub>Harness to the programmer</sub></td>
</tr>
</table>
</div>

### Results

**What went well**

- The teardown went cleanly and the terminal stayed intact, which made every later step reversible.
- The label on the chip identified the part and the firmware revision, which made the documentation side of it quick.
- Reading the EPROM and writing it back worked, so the risky part of the job turned out to be the mechanical work rather than the firmware.
- Putting the ZIF socket in before the chip went back was the decision that made the rest of the work cheap - every later change was a pull and a push.
- The terminal running a message of my own on its own display, from its own firmware, is the result the whole project was aiming at.

**What went wrong**

- The ribbon harness is bulky and fragile, and it was the source of most of the intermittent behaviour during the work.
- Working through a breadboard with many jumpers made intermittent faults hard to isolate.
- The microscope lighting was essential for reading the board, which made progress slow.
- Soldering a socket onto a board that was never designed for one is a permanent change to an otherwise untouched board.
- The original firmware did not survive - what is on the chip now is the modified version.

**What I would change in the next iteration**

- Replace the breadboard programmer with a dedicated programmer so the rig is repeatable.
- Document the firmware's structure and the message format the terminal uses.
- Try a larger change - a different screen layout rather than a line of text.
- Look at the card reader side of the board as well.
- Keep a copy of the original firmware dump alongside the modified one.

### Full build gallery

<div align="center">

<table>
<tr>
<td width="33%" align="center"><img src="photos/01-terminal-opened.jpg" width="280" alt="The opened terminal showing the main board with the reader modules and the ribbon connectors"><br><sub>Terminal opened</sub></td>
<td width="33%" align="center"><img src="photos/02-terminal-rear-interior.jpg" width="280" alt="The inside of the rear housing showing the main PCB, the coin cell and the speaker"><br><sub>Rear interior</sub></td>
<td width="33%" align="center"><img src="photos/03-terminal-front.jpg" width="280" alt="The front of the ZON Jr XL with the keypad and the display"><br><sub>The terminal, front</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/04-eprom-close-up.jpg" width="280" alt="Close-up of the firmware EPROM with its paper label, removed from the board"><br><sub>The EPROM</sub></td>
<td width="33%" align="center"><img src="photos/05-eprom-in-hand.jpg" width="280" alt="The EPROM held between fingers with its paper label identifying it"><br><sub>Chip identified</sub></td>
<td width="33%" align="center"><img src="photos/06-eprom-in-hand-detail.jpg" width="280" alt="The EPROM in hand, showing the full markings"><br><sub>Chip markings</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/07-programmer-setup.jpg" width="280" alt="The breadboarded programmer and the ribbon harness on the bench next to the terminal"><br><sub>Programming setup</sub></td>
<td width="33%" align="center"><img src="photos/08-bench-with-inspection-lighting.jpg" width="280" alt="The whole setup under blue inspection lighting"><br><sub>Bench under inspection lighting</sub></td>
<td width="33%" align="center"><img src="photos/09-harness-to-programmer.jpg" width="280" alt="The ribbon harness running from the terminal to the breadboarded programmer"><br><sub>Harness to the programmer</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/10-harness-into-terminal.jpg" width="280" alt="The ribbon harness plugged into the terminal's internal programming connector"><br><sub>Harness into the terminal</sub></td>
<td width="33%" align="center"><img src="photos/11-main-board-close-up.jpg" width="280" alt="Close-up of the terminal's main board inside the case, with its large ICs, the coin cell and the buzzer"><br><sub>Main board, close up</sub></td>
<td width="33%" align="center"><img src="photos/12-terminal-and-board-on-the-desk.jpg" width="280" alt="The terminal and its opened board side by side on the bench"><br><sub>Terminal and board</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/13-harness-and-programmer-detail.jpg" width="280" alt="Detail of the ribbon harness and the breadboarded programmer"><br><sub>Harness and programmer</sub></td>
<td width="33%" align="center"><img src="photos/14-complete-setup.jpg" width="280" alt="The complete setup: programmer, breadboard and terminal together"><br><sub>The complete setup</sub></td>
<td width="33%" align="center"><img src="photos/15-custom-message-on-display.jpg" width="280" alt="The terminal's own display showing a custom message from the modified firmware"><br><sub>Custom message on the display</sub></td>
</tr>
<tr>
<td width="33%" align="center"><img src="photos/16-setup-with-laptop.jpg" width="280" alt="The setup next to a laptop, with the programmer connected to it"><br><sub>Setup with the laptop</sub></td>
<td width="33%" align="center"><img src="photos/17-programmer-and-terminal-board.jpg" width="280" alt="The breadboarded programmer and the terminal's board on their own"><br><sub>Programmer and board</sub></td>
</tr>
</table>
</div>

### Credits and references

- This project follows **[Reverse engineering / schematics for the VeriFone ZON Jr XL](https://jhallenworld.blogspot.com/2012/08/reverse-engineering-verifone-zon-jr-xl.html)** by Joe Hallen, whose teardown and analysis of the same terminal is the reference for the hardware.
- The terminal and its firmware remain the property of their original owners. This project is a teardown and a study of the hardware; no transaction data was captured and none of the findings are used for anything but understanding the machine.

---

<p align="center"><sub>Part of the <a href="https://github.com/Panzer00Z">Panzer00Z</a> hardware portfolio &middot; <a href="https://github.com/Panzer00Z/Panzer00Z">profile &rarr;</a></sub></p>
