source: Book Plantz, Intro to computer org

| **Property**    | **Symbol** | **Unit**        | **Field Type** | **Opposes Change in...** |
| --------------- | ---------- | --------------- | -------------- | ------------------------ |
| **Resistance**  | $R$        | Ohms ($\Omega$) | None (Heat)    | Current Flow (constant)  |
| **Capacitance** | $C$        | Farads ($F$)    | Electrical     | **Voltage**              |
| **Inductance**  | $L$        | Henrys ($H$)    | Magnetic       | **Current**              |
# resistance
- impedes current flow
- hence dissipates energy
- the electrical energy is transformed into heat
- primary consumer of power
# capacitance
- stores energy in an *electrical* field
- *voltage* across a capacitance cannot change instantaneously
- cause it takes time to store energy, so it impedes changes in voltage
# inductance
- stores energy in a *magnetic* field
- *current* through an inductance cannot change instantaneously
- cause it takes time to store energy, so it impedes changes in current
# impedance
- all of the above
- **Resistance** is the opposition to current in **DC** (steady state). **Impedance** is the total opposition to current in **AC** (changing state).
> **The Formula Concept:** Impedance (Z) combines Resistance (R) and **Reactance** (X). Reactance is the "resistance" provided specifically by capacitors and inductors because of the frequency of the signal.
# Passive components
- cannot be controlled electronically
- they simply consume or store energy:
	- resistors (resistance)
	- capacitors (capacitance)
	- inductor (inductance)
- **Definition:** They do not require a separate power source to do their job, and they **cannot provide gain** (they can't make a signal "bigger" or "stronger").
- **Resistor Example:** In IoT, you'll use "Pull-up" or "Pull-down" resistors to ensure a digital pin isn't "floating" in an unknown state.
# Active components
- components that are controlled electronically
	- transistors
- **Definition:** They can control the flow of electricity (like a switch) and can **amplify** a signal.
- **Transistors:** The "building block" of computers.
    - Think of a transistor as an **electronically controlled valve**. By applying a tiny bit of current to one leg, you can control a massive flow of current through the other two legs.
    - This is how 0s and 1s are physically created.