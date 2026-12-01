# Requirements and source documents

The controller was specified from the documents listed here. They belong to their authors and are not included in this
repository; this page only cites them. Where a number in one of them and a number in the code disagree,
`firmware/src/config/ctrlr_config.h` says what the firmware does.

| Document | Date | Pages | Concerns |
|---|---|---|---|
| A. H. Seltzman, *Design of a Resonant Soft Switching Power Supply for Stabilized DC Impulse Delivery*, M.S. thesis (Electrical Engineering), University of Wisconsin-Madison | 2012 | 189 | the resonant switch-mode supply and its original microcontroller control system |
| *Limiter Power Supply Controller Functions & Specifications* | March 2026 | 5 | the limiter bias supply |
| *Transrex Upgrade Plan*, Revision 1 | 2026-07-10 | 7 | the Transrex ISR-2126 magnet supplies, a further use of the same board |

What each one covers:

* **Thesis.** Design and construction of a multi-phase resonant switching supply for a stabilised high-voltage DC pulse:
  topology review, design requirements, the power stage, a microcontroller-based control system for feedback stabilisation,
  and harmonic mitigation.
* **Limiter specification.** The supply's topology (an H-bridge of SiC MOSFETs across a capacitor bank, 100 kHz switching, an LC
  output filter), the gate drivers and their fibre status signal, gate control (all gates low between shots, adjustable dead
  time, a 100 ms lock-out after a fault, closed loop on the filtered output voltage with open loop first), the shot sequence
  for the capacitor bank, and the crowbar.
* **Transrex upgrade plan.** The existing open-loop system, its problems, and the planned closed-loop control of the supplies.
