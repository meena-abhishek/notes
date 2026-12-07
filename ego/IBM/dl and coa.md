# Lecture 1: Introduction, Fundamentals, Transistors, Gates


![[expanded_view_coa.png|600]]

#transistors

![[doping.png|600]]

electrons flow from negative to positive terminal via holes. some electrons get attracted to positive terminal and leave holes which are filled by other electrons.
both of these types are neutral. there are extra electrons in n-type due to phosphorous but it also brings one extra proton.

#pn_junction

![[pn_junctions.png|600]]

connect n-type and p-type together, extra electrons from n-type would jump to fill holes in p-type

When you connect the battery, the negative terminal injects electrons into one end of the crystal, and the positive terminal pulls electrons out of the other end. Inside, those free electrons drift toward the positive side, and the battery keeps resupplying them, so you get a steady current. The crystal stays neutral overall, because every electron that leaves at the positive end is replaced at the negative end.

Right, those four bonded electrons mostly stay put, so they're not what carries the current. Phosphorus has five valence electrons, and that fifth one has no bond to join, so it's only **weakly held**, with a binding energy of roughly 45 millielectron volts, which room temperature heat easily overcomes.

Once it's free, it sits in the conduction band and moves around randomly. When you connect the battery, you create an electric field across the crystal, and that field pushes these free electrons in one direction, toward the positive terminal. That net drift is the current.


depletion region, no charge carriers

![[npn_with_battery.png]]

transistor - current control switch
if we establish a small current from base to the emitter, the transistor will switch on and it will allow a very large current to flow from collector to the emitter. electrons flow from emitter to collector.

![[bjt_transistors.png|600]]

Great question. It doesn't matter because the math and the physical effects come out the same either way. Electrons moving one way carrying negative charge is electrically equivalent to positive charge moving the opposite way. Both give the same current in amps, the same heating in a resistor, the same magnetic field, and the same voltage drops.

![[npn_working.png]]

N-type is heavily doped, electron density is high, some electrons from collector gets attracted to holes in base, this make a positive region in collection, now electrons from emitter that are diffusing into the base holes are attracted towards this positive region and diffuse from base to collector, thus current flows from the emitter to collector after applying a small current from emitter to base.


The next level of abstraction is analog circuits, in which devices
are assembled to create components such as amplifiers. Analog circuits
input and output a continuous range of voltages. Digital circuits, such as
logic gates, restrict the voltages to discrete ranges, which we will use to
indicate 0 and 1. In logic design, we build more complex structures, such
as adders or memories, from digital circuits.

For example, a
computer scientist cannot fully optimize code without understanding the
architecture for which the program is being written. A device engineer
cannot make wise trade-offs in transistor design without understanding
the circuits in which the transistors will be used. We hope that by the
time you finish reading this book, you can pick the level of abstraction
appropriate to solving your problem and evaluate the impact of your
design choices on other levels of abstraction


▸
Hierarchy involves dividing a system into modules, then fur-
ther subdividing each of these modules until the pieces are easy to
understand.
▸
Modularity states that modules have well-defined functions and
interfaces so that they connect easily without unanticipated side
effects.
▸
Regularity seeks uniformity among modules. Common modules are
reused many times, reducing the number of distinct modules that
must be designed.

The amount of information D in a discrete valued variable with N
distinct states is measured in units of bits as
$D=\log_{2}{n}$  bits

Modern mainframes like IBM's Z series use multi-core microprocessors, so each chip is itself several cores. These chips are grouped into modules, modules into drawers, and drawers into a single cabinet, so one machine can have dozens or even a couple hundred cores in total.

*KB, KiB, Kib, Kb*

- sign/magnitude - need to decide everytime which 0's rep to follow
- two's complement - most significant bit position has a weight of −2N−1 instead of 2N−1.

It is called the
one’s complement because
when you add the numbers
together, you get all 1’s. For
example, 0110111 + 1001000
= 1111111.

in 2's complement addition, discard carry
Subtraction is performed by taking the two’s complement of the sec-
ond number, then adding.

Yes, but you may not need one, because two's complement addition doesn't require any special step. The same adder that handles unsigned numbers handles signed ones. You just add the bit patterns and discard any carry out of the top bit. That's the whole appeal of the representation.

**Where the "complement" work does happen:** subtraction. To compute A - B, the processor needs -B, which is the invert-all-bits-then-add-1 operation. Even here there's no separate slow unit. The ALU does it inside the adder with two small tricks:

- A row of XOR gates in front of the B input. A control signal tells them to either pass B through unchanged (for addition) or flip every bit (for subtraction).
- The same control signal is fed into the adder's carry-in at the lowest bit. That supplies the "+1" for free.

It should make sense that there is one
more negative number than positive number because there is no −0.

The
most negative number 10…0002 = −2N−1 is sometimes called the weird
number. Its two’s complement is found by inverting the bits (producing
01…1112) and adding 1, which produces 10…0002, the weird number,
again. Hence, this negative number has no positive counterpart.

Adding two N-bit positive numbers or negative numbers may cause
overflow if the result is greater than 2N−1 − 1 or less than −2N−1. Adding
a positive number to a negative number never causes overflow. Unlike
unsigned numbers, a carry out of the most significant column does not
indicate overflow. Instead, overflow occurs if the two numbers being
added have the same sign bit and the result has the opposite sign bit.

sign extension

![[binary_no_systems.png|500]]

buffer

1.6 BENEATH THE DIGITAL ABSTRACTION

A digital system uses discrete-valued variables. However, the variables
are represented by continuous physical quantities

VDD has
dropped to 3.3 V, 2.5 V, 1.8 V, 1.5 V, 1.2 V, or even lower to save power
and avoid overloading the transistors.

The mapping of a continuous variable onto a discrete binary variable is
done by defining logic levels, as shown in Figure 1.23. The first gate is
called the driver and the second gate is called the receiver.

The output of the driver is connected to the input of the receiver. The driver produces
a LOW (0) output in the range of 0 to $V_{OL}$ or a HIGH (1) output in the
range of $V_{OH}$ to $V_{DD}$.
$V_{IL}$ , $V_{IH}$ 

forbidden zone

The noise margin
(NM) is the amount of noise that could be added to a worst-case output
such that the signal can still be interpreted as a valid input. 

![[noise_margins.png|600]]

$V_{DD}$ - drain voltage / power
$V_{ss}$ - source voltage / ground

If noise causes the voltage to droop by
1 V before reaching the input of the receiver,  the receiver may
not sense a proper HIGH input.

A reasonable place to choose the logic levels is where the slope
of the transfer characteristic dV(Y)/dV(A) is −1. These two points are
called the unity gain points. Choosing logic levels at the unity gain
points usually maximizes the noise margins. If VIL were reduced, VOH
would only increase by a small amount. But if VIL were increased, VOH
would drop precipitously.

### re-read pg 47 VTC

![[unity_points.png]]










