source: TCM IoT course

# What is electricity
## Atom level
`Nucleus`:
- neutrons (neutral)
- protons (positive)
	- fixed number (determines `atomic number` (the element's identity))
`Orbit/shells`:
- electrons (negatively charged), is attracted to positive charge of protons
- much lighter
- can move from atom to atom (either leaving or joining)
`Valence Shell`:
- most outer ring/shell
- electrons here determine the chemical reactivity and electrical conductivity
- holds loosely bonded electrons that can travel easily from atom to atom
- eg Copper $\text{Cu}$, excellent conductor as single valence electron, very loosely bonded
`Ion`:
- negative or positive charged $+$ atom; aka an atom that has gained or lost electrons, resulting in a net electrical charge.
`Anion`:
- negatively charged $-$ (electron surplus)
`Cation`:
- positively charged (proton surplus/electron deficit)
> freely flowing valence electron not yet electricity; we need control of flow for that. **Electricity (Current)** is the _directed_ drift of these electrons in response to an external force (Voltage).
## Terminology/concepts
*Electrical current* (`I`):
- flow of electricity, movement of electrical charge
- a stream of charged particles (eg electrons) moving through conductor
- measured in `Amps (A)`
- electrical current goes in opposite direction of flow of electrons
> so, current is kind of like the **water flow rate**/amount of water flowing, how much water goes through pipe per second

*Electrical Potential Difference* (`V`):
- it's what pushes the electrons to move them (eg battery)
- measured in `Volts (V)`
- eg battery and wires: negative electrons want to flow to positive side of battery
- the energy creates heat and would cause fire without electrical component in the middle to use/transform that energy eg into light
> so, volt is kind of like the **water pressure**

*Electrical Power* (`W`)
- amount of power delivered over time (not equal energy)
- proportional to *flow of electrons and charge imbalance* that is pushing them through
	- aka proportional to `current` x `voltage`
	- `Power (W) = I x V`
> so, power is **total energy transferred per second**, '*how much work it can do*'

> power is converted into heat in the resistor.

*Electrical Resistance* (`Ohm`)
- amount of current that flows for specific voltage is proportional to resistance of material it flows through
- great conductor = little resistance
- light bulb = more resistance
- hence energy goes into bulb and is not lost in wire as heat
> Electrical Resistance: measure of object's opposition to the flow of electric current. It's the opposite of conductivity and measured in `Ohm`  Ω
> in the water example, resistors would help slow down the current

## Electrical Laws - how it all connects
- I increase voltage (source), and electrical current increases proportionally (double voltage, double current... assuming constant resistance).
- I decrease voltage (source), and current decreases proportionally.
- If I increase resistance (R) while keeping voltage source (V) constant, the current (I) will decrease (but voltage will drop across resistor in proportion to current).
> So, a voltage drop across a resistor depends on the current flowing through it and its resistance.
- The total **voltage** from the power source remains the same, but because current decreases (due to resistance increase), the voltage drop (amount of energy dissipated by the resistor) also decreases.
> The **power dissipated** by the resistor (in the form of heat) also decreases because power is `P = I^2 * R`, and if the current decreases, the power decreases.
### Calculate Voltage (V):
Law 1: *Ohms Law* = `V = I * R`  
-> maybe better to call it *voltage drop*, aka the voltage drop across a resistor/component = *is the voltage that is used up by resistor/component*
-> and a resistor/component's voltage drop depends on the current flowing through it:
- with a 10 V source and 10 Ohm resistor, we'd have this current: `I = V/R = 10V / 10 Ohm = 1A`
- and this would result in a `10 V` drop across the resistor (`V = I * R = 1A * 10 Ohm = 10 V)
> So, even if the resistor could handle more, it just drops what is needed based on the current in the circuit.
### Calculate Power (W): 
Or: how power dissipates aka converts into heat across a resistor
- `P = I * V `
- `P = I^2 * R` 
- or if you know voltage across resistor and its resistance: `P = V^2 / R`  (by using Ohm's law and substituting)
- depending on what values are known

#### Law 2: *Kirchov's Voltage Law*: ==the sum of all voltages across a closed loop circuit is zero==
- eg: power source of 9V and resistor of 9V
- current is equal throughout entire closed loop
- it means any voltage gains (eg battery) must be equal to voltage drops (eg resistor, light bulb) in a *closed loop*
- you simply can't  have a voltage drop that is greater than the voltage source
- in real circuits `KVL` will be satisfied naturally: 9V battery, resistor that drops 5V (due to Ohm's law), a current that then passes through another component or resistor and the remaining 4V must be dropped to satisfy KVL
> so a resistor's voltage drop is not a fixed value, it depends on the current flowing through it

Law 3: *Kirchov's Current Law (KCL)* ==the sum of currents entering a node equals the sum of currents leaving the node.==

- series circuit:
	- current remains the same through both resistors in series
	- while voltage is split in proportion to the resistance (Ohm's law)
	- resistance in series is added together
- parallel circuit:
	- voltage remains constant across both parallel circuits (K's voltage law)
	- while current is split in proportion to the resistance (current has more than one path to flow)
	- adding two voltage sources in parallel does not increase voltage - it splits the current demand on each voltage source... *extends the life of a battery as each of them has a lower current draw.*

