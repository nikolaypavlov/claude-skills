# Product hardware rules

Twenty-one rules for a board that becomes a product: power, protection, layout,
radio, test, firmware hooks and the enclosure. They sit beside the RF rules in
`stackup-impedance.md`; where the two overlap, that file has the detail and
this one points to it.

Source: John Teel, "Hardware design rules you should never break",
Predictable Designs, published 2026-12-02,
https://predictabledesigns.com/hardware-design-rules-never-break/. Rules are
paraphrased here; numbers quoted from the article are its examples, not
defaults. Regulatory dates and fines are as the article stated them on that
date; check the current text of the rule before relying on one.

Each rule has an id (`HR-nn`) so a review finding can cite it.

## Power and protection

**HR-01. Do not design your own AC-to-DC supply.** Mains input brings shock
and fire risk and a safety certification (UL, IEC 62368-1: creepage,
insulation, fault behaviour) that the article puts at USD 10,000 or more and
months of time. Use a certified external adapter, and confirm it meets the
adapter efficiency rules of every market. If the supply must be internal, use
a pre-certified AC-DC module; wiring, spacing and the enclosure still need a
safety review.

**HR-02. Never charge a lithium cell without a dedicated charger IC and
protection.** Li-ion and LiPo need constant current then constant voltage
(usually 4.2 V) until the current tapers. Not a resistor, a diode or a
firmware-switched transistor. The charger's thermistor input goes to a
thermistor on the cell, so charging stops when the cell is too hot or too cold;
charging below freezing damages the cell permanently. A protection circuit cuts
off on overcharge, over-discharge and short; most pre-certified packs include
it.

**HR-03. Protect the input.** Assume the wrong adapter (a 12 V adapter often
has the same barrel plug as a 5 V one), a reversed battery and hot plugging.
- Reverse polarity: series Schottky if a few tenths of a volt of drop is
  acceptable, otherwise a P-channel MOSFET wired for reverse protection.
- Overvoltage: an overvoltage protection IC that disconnects the input; a TVS
  for fast spikes.
- Short: a fuse or resettable PTC sized to protect the traces and the wiring,
  so a short gives a dead product, not a melted one.

**HR-04. ESD protection on every external connection.** On-chip ESD structures
are rated for factory handling, not for a customer's finger on a USB port, and
the CE lab discharges thousands of volts on purpose.
- An ESD diode where each signal from a connector or exposed metal enters the
  board; a low-capacitance part on fast lines such as USB data.
- A TVS on power inputs: plugging in an adapter can overshoot to almost twice
  the nominal voltage. Pick one that stays off at nominal input and clamps
  below the regulator's absolute maximum.

**HR-05. Do not trust a ceramic capacitor's printed value.** X5R and X7R lose
capacitance under DC bias; the article's example is a 10 uF 6.3 V part at
about 3 uF with 5 V across it. Below the regulator's minimum output
capacitance an LDO can oscillate and a switcher ripples more than designed.
Read the manufacturer's DC bias curve (Murata and TDK publish them) at the
operating voltage; a larger package or a second part helps, but the curve
decides, not the voltage rating.

**HR-06. Count quiescent current in a battery product.** In a product that
mostly sleeps, the regulator's idle draw can be the largest drain. The
article's example: an AMS1117 at about 5 mA empties 1000 mAh in about 8 days
with everything else off; low-power regulators draw under 1 uA. Battery
measurement dividers and LEDs left on also draw continuously. Do not take sleep
current from the schematic (the article recounts a layout-parasitic transistor
that the schematic did not show): measure it on a prototype with a meter that
resolves microamps.

## Circuit behaviour at reset

**HR-07. No floating MOSFET gate during reset.** MCU pins are high impedance
from power-up until firmware configures them, which can take milliseconds or
more; a floating gate can drift on and drive a motor, heater or pump. Hold the
gate off with a resistor (typically about 10 k): pull-down for a low-side
N-channel, pull-up to source for a high-side P-channel, and the same on a gate
driver input. Check the reset state of the exact pin: some pins enable an
internal pull-up or output a signal during boot, which a pull-down may not
overcome.

**HR-08. Ship with the watchdog on.** Without it a hung MCU (an I2C sensor
holding SDA low, a rare overflow) stays hung until power is cycled, and the
customer returns the product instead. Do not service the watchdog from a timer
interrupt, which keeps firing when the main loop is stuck; service it from the
main loop, after confirming every critical task is still running.

## Layout and EMC

**HR-09. Never break the ground plane under a signal.** Return current flows
directly under its signal; a break forces a detour that adds inductance, makes
a radiating loop and couples noise. Common breaks: slots for a trace, cutouts
around mounting holes, rows of via anti-pads that merge into one gap, and an
analog/digital split crossed by a signal. When a signal changes layers to a
different reference plane, put a ground via next to the signal via. A two-layer
board is hard to keep whole (bottom traces slice the plane, and on 1.6 mm the
plane is far from the signals); unless almost all routing stays on top, prefer
four layers with a dedicated ground. Before ordering, view the ground layer
alone and look for gaps, slots and merged via rows. The only intended voids are
datasheet keepouts, such as under an antenna. RF detail:
`stackup-impedance.md`.

**HR-10. Do not star-ground a mixed-signal board by default.** A star's long
traces break fast return paths in the same way. Use one solid ground plane
under all signal routing and control noise with placement and short current
loops. A star still fits audio and power circuits, including the small local
ground around a switching regulator.

**HR-11. Stitch the ground planes.** Without stitching vias the return current
cannot take the shortest path, and gaps between planes act as radiating slots.
Place them generously: along board edges as a fence, around fast routing, and
around RF circuits and antenna feed lines. The pitch rule for RF is in
`stackup-impedance.md`.

**HR-12. Keep cable connectors on one edge.** Noise current across the board
creates small voltage differences between its edges; two cables on opposite
edges act as a dipole, and a few millivolts can fail radiated emissions. Group
cable connectors on one edge and keep regulators and clocks out of the space
between them. If opposite edges are unavoidable, give each connector a good
ground or shield connection and filtering. Connector positions are usually
fixed during enclosure design, so decide them then.

## Radio

**HR-13. Use a pre-certified module for a first wireless product.** A bare
radio chip still needs its crystal, flash and antenna circuit, so the BOM
saving is smaller than it looks, and it needs full intentional-radiator
testing (FCC and equivalents) that the article puts well over USD 10,000; a
failed RF layout means a respin and another test round. At USD 1 saved per
board, USD 10,000 of testing breaks even at 10,000 units. If size is the
constraint, look for the vendor's small-form modules.

**HR-14. No copper under the antenna.** Copper under an antenna detunes it and
absorbs energy. The antenna or module datasheet defines a keepout with no
copper, traces or parts on any layer; keep metal screws and standoffs away too.
A module whose keepout is violated no longer performs as certified, which can
surface in compliance testing. Copy the clear area around the antenna on the
vendor's dev board exactly.

## Test and production

**HR-15. Put test points on the board.** Production fixtures use pogo pins
that need dedicated pads; adding them later is a new revision. Test points on
every power rail, every communication bus, and every signal needed to program
or debug, and especially on nets that only reach QFN or BGA pins. The pre-order
form of this rule is in `dfm-order.md`.

**HR-16. Lock the debug port in production.** An open SWD or JTAG port lets
anyone with a debugger read the firmware. Use the part's own protection
(STM32 readout protection levels, Nordic access port protection, ESP32 eFuse to
disable JTAG plus flash encryption) as the last production programming step,
after the firmware is loaded and tested. The highest STM32 level is
irreversible: choose the level that blocks readout but still allows a full
erase for warranty repair.

## Firmware the hardware must allow for

**HR-17. A secure, recoverable update path.** Every image signed and verified
by the device before it runs. Recoverable: two images in flash, keep running
the old one until the new one is verified, then switch, so a failed download or
a power loss cannot brick the unit. Size flash (internal or external) for two
images when choosing the MCU, and set up the bootloader before the first unit
leaves the factory.

**HR-18. No shared default password.** As the article states: the UK has
banned universal default passwords on connected consumer products since April
2024 (fines up to GBP 10 million or 4% of global revenue), California has
required unique or user-set passwords since 2020, and EU rules for connected
radio products in force from August 2025 treat a shared default as a failure,
which blocks CE self-certification. Print a unique password per unit on the
label, or force the user to set one at first power-up.

## Enclosure

**HR-19. Minimise the number of molded parts.** Every separate molded part
needs its own mold, thousands to tens of thousands of dollars each, while extra
3D-printed parts cost almost nothing, so prototypes hide this cost. Merge
parts, use stock parts, and for small parts of similar size ask the molder
about a family mold.

**HR-20. Design out undercuts.** A snap, side hole or outside groove traps the
part in a two-part mold. Side actions work but add tooling cost, a wearing
mechanism and a failure point on every cycle. First try to redesign the feature
so it is not an undercut, or put a hole in the wall directly below it so the
mold forms the feature through the hole.

**HR-21. Do not trust snap fits tuned on a 3D printer.** Molded ABS or
polycarbonate differs in stiffness, friction and shrinkage from the printed
material, and a snap reinforced to survive printing is often too stiff when
molded. Prefer screws where a snap is not essential. Where it is, test the
critical snaps in the production plastic (for example CNC-machined from real
ABS or PC) and leave room to adjust after the first molded samples.
