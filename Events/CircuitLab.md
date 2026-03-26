# Circuit Lab S.O. 2025-26 Notes

## *Section 1:* Basics

* **Voltage, Current, Resistance, and Ohm's Law**
* **AC and DC**
* **Power and Energy Consumption**
* **Electric Fields and Magnetic Fields**

## *Section 2:* Diagrams and Applications

* **Circuit Diagrams**
* **Series and Parallel Circuits**
* **Breadboards and PCBS**
* **Power Sources**
* **Input Devices**
* **Resistors**
* **Inductors and Capacitors**
* **Motors and Generators**
* **Electrical Systems and Safety**
* **Measurement Tools**

## *Section 3:* Important People

* **Alessandro Volta**
* **André-Marie Ampère**
* **Benjamin Franklin**
* **Charles-Augustin de Coulomb**
* **Georg Ohm**
* **Luigi Galvani**
* **Michael Faraday**
* **Nikola Tesla**
* **Thomas Edison**
  
## *Section 4:* Practice Problems and Tests

* **Division C Tests**

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

## Section 1 : Basics

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Voltage, Current, Resistance, and Ohm's Law

**Voltage** is the measure of how much pressure electrons are facing (A.K.A. their speed) in a circuit. It can also be described as a potential difference that pushes electrons through the circuit.

* ***Measured in volts ($V$)***

**Current** is the measure of the flow of electrons through a circuit. More specifically, it measures how many electrons are passing through a point every second.

* ***Measured in amperes ($A$)***

**Resistance** is a force that resists current- like friction resisting movement. More resisitance means less charge as less electrons can flow through the circuit.

* ***Measured in ohms ($\Omega$)***

A **Coulomb** is equal to the amount of electrons passing through a point in one second (approximately $6.24e18$ electrons).

* Coulombs and Amperes are proportional:

$$1\ Coulomb=1\ Ampere*1\ Second=6.24*10^{18}\ Electrons\ In\ One\ Ampere$$

$$1\ Ampere=\frac{1\ Coulomb}{1\ Second}=6.24*10^{18}\ Electrons\ Flowing\ Per\
 Second$$

**Ohm's Law** is a relationship between these three measurement developed by Georg Ohm. The law describes the following:

*$V$ is voltage, $I$ is current, $R$ is resistance*

$$Solving\ for\ voltage:\ V=IR$$

$$Solving\ For\ current:\ I=\frac{V}{R}$$

$$Solving\ For\ resistance:\ R=\frac{V}{I}$$

This shows how all three of these properties are related to each other.

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### AC and DC

**DC** *(or Direct Current)* circuits will always have the same polarity. This means that electrons will always flow in the same direction.

**AC** *(or Alternating Current)* circuits will periodically flip the polarity causing electrons to change direction. The rate at which the polarity changes is called the *frequency*.

<img src = "https://www.raypcb.com/wp-content/uploads/2023/01/Alternating-Current-vs.-Direct-Current.webp" style = "width: 500px" alt = "AC versus DC"></img>

Since voltage is the potential difference, it represents the direction and the speed with which the electrons are moving. For a DC circuit, the voltage will remain constant. However, the voltage of an AC circuit will oscillate back and forth based on the frequency.

Furthermore, since current and voltage are proportional to each other, a change in voltage means that the same applies to current (constant versus oscillating behavior).

<img src = "https://d2l5fmr30k3xxq.cloudfront.net/wp-content/uploads/2024/12/AC-and-DC-signals.webp" style = "width: 500px" alt = "AC and DC voltages and currents"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Power and Energy Consumption

The total energy in a ciruit is called the **power** of the circuit.

* ***Measured in Watts ($W$)***

The total amount of power is the total potential difference for every electron in a circuit:

$$Total\ Power:\ P=VI$$

*$V$ is the voltage of a circuit and $I$ is the current in a circuit.*

Furthermore, deriving from Ohm's law, we can find power from resistance as well.

$$Total\ Power:\ I^2R$$

$$Total\ Power:\ \frac{V^2}{R}$$

*$R$ is the resistance of a circuit*

Most electronics have a power rating showing how much power they consume. For example, a 60 watt light bulb requires 60 watts of power to stay lit.

Sometimes watts are measured in watts per hour showing how many are produced or used. These are watt-hours or how many watts of power a devie uses every hour.

* For example, a 3600 watt-hour (3.6 kiloWatt-hour) light bulb uses 3600 wattt of power every hour (1 watt per second).

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Electric Fields and Magnetic Fields

Whenever you have flowing electrons, a *magnetic* and an *electric* field is formed. This is called an **electromagnetic field**.

* ***Measured in Volts per Meter ($\frac{V}{M}$) or Newtons per Coloumb ($\frac{N}{C}$)***

The strength of the electric field is proportional to the voltage and the strength of the magnetic field is proportional to the current.

* ***Measured in Teslas ($T$) or Amperes per Meter ($\frac{A}{M}$)***

$$Electric\ Field\ Strength:\ E_E=\frac{-V}{D}$$

$$Magnetic\ Field\ Strength:\ E_M=\frac{\mu_0 I}{2 \pi r}$$

*Formulae based on current in a wire*

*$\mu_0$ is the constant for air permeability, $r$ is the radius of the wire*

**The Right Hand Rule** is a method that allows you to determine the direction of a magnetic field around a wire.

* Grasp your hand around a wire
* Point your thumb in the direction of the electrical current
* The way your fingers curl is the direction of the magnetic field

<img src = "https://lh5.googleusercontent.com/proxy/F5ETOfF98frd5hDZxzmbqdtQyKLH3Ikflh19ixaV-Y6mDE7N5yyHRc-7P4bQfkmi4IDwV3Sk8wSN9nTw8vtJLxzigzAKQ_XaDcT6viOVbUohccUHHFAKYw" style = "width: 500px" alt = "Right Hand Rule"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

## Section 2 : Diagrams and Applications

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Circuit Diagrams

A **circuit diagram** is a 2-dimensional drawing of a physical circuit. Every device and piece is given a different symbol for differentiation.

<img src = "https://www.pathwayz.org/Node/Image/url/aHR0cHM6Ly9pLmltZ3VyLmNvbS9HNzIzRUt0LmdpZg==.gif" style = "width: 500px" alt = "Circuit versus Physical diagram"></img>

A **complete circuit** is a circuit where electricity and fully flow as shown in a diagram with a closed loop.

An **incomplete circuit** is not closed and has no current nor voltage because electrons cannot flow.

<img src = "https://woodovoodo.weebly.com/uploads/1/8/8/3/18835524/2115257_orig.gif" style = "width: 500px" alt = "Complete and Incomplete Circuits"></img>

**Kirchhoff's Circuit Laws** are a set of two laws that all circuits obey that describe the passage of current and voltage throughout

* ***Kirchhoff's Current Law:*** At any device, the current in is equal to the current out.
* ***Kirchoff's Voltage Law:*** The voltage rises in the circuit plus the voltage drops is always equal to 0.

<img src = "https://www.sciencefacts.net/wp-content/uploads/2020/07/Kirchhoffs-Law.jpg" style = "width: 500px" alt = "Complete and Incomplete Circuits"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Series and Parallel Circuits

A **series** in a circuit is when there are multiple devices hooked up to eahc other.

Kirchhoff's Laws are normal here, and the total resistance of the circuit is the sum of all the resistances.

$$Total\ Resistance=\Sigma R$$

*$R$ is a piece of resistance in the circuit*

<img src = "https://www.pathwayz.org/Node/Image/url/aHR0cHM6Ly9pLmltZ3VyLmNvbS84c2xIVGxhLmdpZg==.gif" style = "width: 500px" alt = "Series Circuit"></img>

a **parallel** circuit is where the electrons diverge into multiple paths with the same voltage but less current.

While Kirchhoff's Voltage Law remains consistent but independent to each branch, while the Current Law has an added effect where every branch gets less current based on how many branches there are.

$$Current\ In\ Each\ Branch=\frac{Total\ Current}{Total\ Branches}$$

The Total Resistance of the circuit is also different and is now the reciprocal of the sum of the reciprocals of each resistance in the circuit.

$$\frac{1}{Total\ Resistance}=\Sigma \frac{1}{R}$$

*$R$ is a piece of resistance in the circuit*

<img src = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQmugmCOSPd0yqEYFX7j5mO7x7vh0t9O-xDCw&s" style = "width: 500px" alt = "Parallel Circuit"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Breadboards and PCBS

A **breadboard** is a device usesd fo playing around with circuits. It has internal connections inside it based on columns and lines for positive and negative terminals.

<img src = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTfJ5i8Y6pCxDwWtbL0ZUn_11kw3n4BeAfVg5lrFdCco7HSxR1rerfpVZY87gFC1IoPUac&usqp=CAU" style = "width: 500px" alt = "Breadboard"></img>

<img src = "https://components101.com/sites/default/files/component_pin/Breadboard-Pinout.png" style = "width: 500px" alt = "Breadboard Connections"></img>

A **PCB** (or printed circuit board) is a more permanent version. It has internal connections inside the wafer for connceting everything and is usially deisgned and then printed at a factory using a CAD (computer aided design) software. You get the eletronics you need and solder them into place.

<img src = "https://www.ipcb.com/public/upload/image/20220407/e3c94e6c70b117c39fbce5ff6aab6e04.jpg" style = "width: 500px" alt = "PCB"></img>

<img src = "https://www.cirexx.com/wp-content/uploads/cirexx-pcb-design-steps.jpg" style = "width: 500px" alt = "PCB Design"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Power Sources

A **Power Source / Supply** is a device that provides a current and voltage to a circuit. This can come in many forms- notably a charger, wall outlet, or battery. They provide a $V_{CC}(+)$ and a $GND(-)$ connection for electrons to flow.

<img src = "https://makeabilitylab.github.io/physcomp/electronics/assets/images/VoltageSourceAndGroundNodes_ByJonFroehlich.png" style = "width: 500px" alt = "VCC and GND diagrams"></img>

*These are some of the symbols used on a circuit diagram.*

There are two main types of batteries:

* **Dry Cell**
  * These batteries are much more portable and easy to handle. They consist of an anode$(-)$ and a cathode$(+)$. There is a thin resistant barrier between them like paper to slow the movement to not destroy the battery as well as a paste to allow ions to move from the anode to the cathode.
    * <img src = "https://homework.study.com/cimages/multimages/16/dry_cell6634385578212206069.jpg" style = "width: 500px" alt = "Dry Cell Battery"></img>
    * Types of dry cell batteries include Lithium-Ion, Aklaline, Zinc-Carbon, Silver-Oxide, and Nickel-Cadmium.
    * These are most commonly used in computers, but also include batteries like AA, AAA, C, D, watch batteries, camera batteries, etc.
    * The electrolyte pastes are usually ammonium chloride or zinc chloride mixed with manganeze dioxide and carbon powder.
* **Wet Cell**
  * Like Dry Cell batteries, there is an anode and a cathode. However, they are suspended in a fluid of electrolytes that functions just like the other battery. These batteries arem uch more dangerous and require much more care to handle.
    * <img src = "https://ecampusontario.pressbooks.pub/app/uploads/sites/3164/2023/03/CNX_Chem_17_05_Lead.jpg" style = "width: 500px" alt = "Wet Cell Battery"></img>
    * These are usually found in bigger appliances like car batteries and solar cells
    * Electrolyte liquids like Sulfuric Acid, Lithium-Ion, Nickel-Cadmium, or Zinc Air are used for the battery.
  
<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Input Devices

There are several different ways to communicate with a circuit. They can be attached to a circuit and allow you to change the output.

* ***Buttons*** are a type of input that allows electrons to flow when you push it.
<img src = "https://gmostofabd.github.io/8051-Push-Button/assets/images/pb_actions.png" style = "width: 500px" alt = "Button"></img>
<img src = "https://www.ourpcb.com/wp-content/uploads/2022/02/4-2.jpg" style = "width: 500px" alt = "Button Circuit Diagram"></img>
* ***Switches*** are like buttons but they stay in a state until changed. There are multiple types of switches:
<img src = "https://www.allaboutcircuits.com/uploads/articles/circuit-with-a-switch-schematic-diagram.jpg" style = "width: 500px" alt = "Slide Switch"></img>
  * ***Slide Switches*** usually have three pins and a conductive slider that connects two of them together. They are used to select which input to be passed as an output.
    * <img src = "https://www.ariat-tech.com/upfile/images/13/20250711161046424.png" style = "width: 500px" alt = "Slide Switch"></img>
  * ***Toggle Switches*** function exactly like buttons but they hold their state. They can either be on (connecting both pins and passing electrons) or off (no connection; incomplete circuit).
    * <img src = "https://www.indicatorlight.com/wp-content/uploads/2024/07/2-pin-rocker-switch-wiring-diagram.webp" style = "width: 500px" alt = "Toggle Switch"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Resistors

A **Resistor** is a material that resists the current of electrons. When electrons pass through it, they collide with some of the atoms of the resistor and dissipate as heat. They come in many different forms:
<img src = "https://cdn.kastatic.org/ka-perseus-images/16b4aecbaae9e2a5e0b50fc70ace724f471ad0c0.svg" style = "width: 500px" alt = "Resistor Diagram"></img>
* Standard resistors are small and thin with two pins and several bands that describe the resistance.
  * <img src = "https://www.elepcb.com/wp-content/uploads/2024/05/4-band-and-5-band-resistor-color-chart.png" style = "width: 500px" alt = "Resistance Chart"></img>
* Photoresistors collect photons and use those to knock electrons into the conductive band of the material and allow it to pass through. This means darkness creates high resistance and light creates low resistance.
  * <img src = "https://engineeringlearn.com/wp-content/uploads/2021/12/LDR-1024x539.jpg" style = "width: 500px" alt = "Photoresistor"></img>
* Potentiometers have a very resistant band with a conductive piece to allow electrons to branch off and back into the circuit at a variable point. Based on the rotation of the potentiometer, electrons will have to face more or less resistance.
  * <img src = "https://anitocircuits.com/wp-content/uploads/2024/09/Potentiometer_Symbol.png" style = "width: 500px" alt = "Potentiometer"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Inductors and Capacitors

**Capacitors** can be used to temporarily store electricity. They can be either charging or discharging. When a current flows through it, electrons will build up inside it which slowly resists the flow of more electrons. A material called a dieletric is placed between two metal plates where the electrons are to insulate it. It is typically made of plastic, ceramic, glass, or paper. When the capacitor discharges, the current stored inside it is released and the charge goes away.

* ***Measured in Farads ($F$)***

* <img src = "https://cdn1.byjus.com/wp-content/uploads/2022/05/Capacitor-And-Capacitance-1.png" style = "width: 500px" alt = "Capacitor"></img>

**Inductors** take the property of electricity that it creates electromagnetic fields and amplifies it. You can create an inductor with asny conductive wire and coiling it into a spiral. The coil causes the fields to form one big magnetic field with a south pole and a north pole. With the right hand rule, the north pole is facing in the direction of your thumb and the south is the opposite. This field also resists a change in current, causing an immediate increase to smooth from low to high and vice versa.

* ***Measured in Henries ($H$)***

The inductance of an inductor can be calculated with $L=\frac{Vs}{I}$ where $L$ is inductance and $V$ and $I$ are voltage and current respectively and $s$ is one second.

* <img src = "https://components101.com/sites/default/files/inline-images/MAGNETIC-FIELD-AROUND-A-LOO.png" style = "width: 500px" alt = "Inductor"></img>

* <img src = "https://www.electronics-tutorials.ws/wp-content/uploads/2013/08/ind26.gif" style = "width: 500px" alt = "Inductor Diagram"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Motors and Generators

**Motors** utilize electromagnetism to create a constant spin. A DC motor is made up of several parts:

* The *Stator* is a stationary magnet which surrounds the motor.
* The *Armature* is a rotating cylinder in the center of the stator. It receives an electric charge and creates a magnetic field which then gets repelled by the stator creating a spinning motion.
* The *Commutator* connects the two terminals of the coil that creates the magnetic field around the armature. They spin with the armature such that when it makes a 180 degree rotation, the current direction flips and causes another rotation.
* The *Brushes* connects the DC power source to the commutator and are connected to the outer motor and do not spin.
* The *Axle (or shaft)* is connected to the armature and points outward to the external part where the actual spinning part of a motor is and is where the magnetic field is centered around.

* <img src = "https://www.powerelectronictips.com/wp-content/uploads/2020/12/dc-motor-basics-636x358-1.jpg" style = "width: 500px" alt = "Motor"></img>

A **Generator** is the inverse of a motor; instead of converting electrical energy into mechanical energy, it does the opposite. A generator uses the same parts as a motor, but now takes in a motion as an input and creates a voltage output. When a spinning magnetic object rotates while surrounded by a stator, the electrons creating the stator's magnetism get pushed out onto the magnetic material forcing a current through.

* <img src = "http://hyperphysics.phy-astr.gsu.edu/hbase/magnetic/imgmag/genhow.gif" style = "width: 500px" alt = "Generator"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Electrical Systems and Safety

All of these machines all come together to make the electricity running through power grids and buildings. The most important needed to create safe and easily maintenanced power grids is the breaker.

A breaker comes with a few different pieces:

* The **Switches** control different sections of the power grid, like in a house where you have a breaker with switches that can control power flow to your kitchen or your laundry room.
* The **Fuse** is a piece of safety equipment that is extremely fragile. If the current or voltage of a power grid changes too much or goes out of what it should be, the fuse will explode and break the connection of the power grid. This cuts off all power in that section, but stops it from exploding or catching fire.
* The **Wires** connecting electricity throughout the grid as well as all the different sections.

There are also electrical safety devices in the sections of a power grid:

* Wall outlets can be very dangerous and if shorts are created in one, you can be shocked very badly. To stop this, we have ground fault protectors which disable the otuflet if a short occurs. These protectors are used everywhere, but one of the best examples is in a wall outlet.

* Electrical and thermal insulation protect wires and other parts of houses and the outside from messing up circuitry which could causae critical malfunctions. This overlal makes maintenance cheaper and less frequent and protects the grid better.

<img src = "https://www.technewsworld.com/wp-content/uploads/sites/3/2021/08/power-grid.jpg" style = "width: 500px" alt = "Power Grid"></img>

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Measurement Tools

There are a few tools that allow you to measure different aspects of a circuit like current, voltage, and resistance. The most important tool is the multimeter. To use it you must:

#### Measure Voltage:

* **1: AC** set your multimeter to measure V~
* **1: DC** set your multimeter to measure V-
* **2:** Choose the number closest but greater than the voltage you expect the circuit to have to get the most accurate reading.
* **3:** Connect the two terminals (usually a red and black wire with a metal head) to the VCC and GND of the circuit respectively.
* **4:** You should now see a reading of the amount of volts your multimeter is reading.

#### Measure Resistance:

* *Follow the same steps as for voltage from step 2 to step 4, but with the part that reads $\Omega$.*

#### Measure Current:

* *Follow the same steps as for the voltage from step 2 to step 4, but with the part that reads A~ for AC and A- for DC.*

## Section 3 :  Important People

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Alessando Volta

<div><img src = "https://nationalmaglab.org/media/zwenyacc/alessandro-volta.png" style = "width: 200px" alt = "Volta"></img>
<img src = "https://media.hswstatic.com/eyJidWNrZXQiOiJjb250ZW50Lmhzd3N0YXRpYy5jb20iLCJrZXkiOiJnaWZcL2dldHR5aW1hZ2VzLTk3NDcwMjUzMi5qcGciLCJlZGl0cyI6eyJyZXNpemUiOnsid2lkdGgiOjI4NX19fQ==" style = "width: 200px" alt = "Voltaic Pile"></img></div>

Born February 18, 1745 and died March 5, 1827, Alessandro Volta was an Italian physicist and chemist who invented the volaic pile. He also was the first person to discover and isolate methane gas.

The **Volatic Pile** is like an early form of a battery, allowing electricity to be stored and released from within.

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### André-Marie Ampère

<div><img src = "https://nationalmaglab.org/media/knamtl0h/andr%C3%A9-marie-amp%C3%A8re.png" style = "width: 200px" alt = "Ampere"></img><img src = "https://lh3.googleusercontent.com/proxy/sSmfA3QmQe9l7MMef9tHmAYW9vduDVBZYs-4g9sQl1CLOIxYIKFQ8U2M9ktIsU-YR4jYKknOaHhr3ZYacaIAlLa05i-y" style = "width: 200px" alt = "Galvanometer"></img><img src = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ-lwwMrL7qNf72i3HmCP_4rtSmOu2RXSgcMK2g1UFIjbMgcf4Q:https://assets.rbl.ms/34312457/origin.jpg&s" style = "width: 200px" alt = "Solenoid"></img>

Born January 20, 1775 and died June 10, 1836, André-Marie Ampère was a French physicist and mathematician who invented the galvanometer and the solenoid.

The **Galvanometer** is an instrument used to measure the electrical current within a circuit
The **Solenoid** is a device that produces a uniform magnetic field when current is passed through it.

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Charles-Augustin de Coulomb

<div><img src = "https://nationalmaglab.org/media/mifkbnx2/charles-augustin-de-coulomb.png" style = "width: 200px" alt = "Coulomb"></img><img src = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQOJE0EeltDWi8R13HisWnvDXR36hsjNXsCX4jxFXMSeVPJW08:https://www.researchgate.net/publication/225252355/figure/fig1/AS:393876897583108%401470918978449/Coulombs-torsion-balance-used-to-establish-the-inverse-square-law-for-the-electric.png&s" style = "width: 200px" alt = "Torsion Spring"></img></div>

Charles-Augustin de Coulomb was a French engineer and physicist born on June 14, 1736 and died August 23, 1806. He is known for his worok with discovering magnetic forces of attraction and repulsion between charges as well as the torsion balance and spring.

A **Torsion Spring** is a type of spring that stores its potential energy rotationally instead of linearly.
The **Torsion Balance** was a device used to measure miniscule charges and magnetic fields.

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Georg Ohm

<img src = "https://nationalmaglab.org/media/ki4fw2vn/georg-ohm.png" style = "width: 200px" alt = "Ohm"></img>

Georg Ohm was a German teacher, mathematician, physicist, and engineer born March 16, 1789 and died July 6, 1854 who spent a good portion of his life teaching and studying the laws of electricity. He is known for developing Ohm's Law.

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Luigi Galvani

<div><img src = "https://nationalmaglab.org/media/i40jqieb/luigi-galvani.png" style = "width: 200px" alt = "Galvani"></img><img src = "https://upload.wikimedia.org/wikipedia/commons/thumb/c/c7/Galvani-frogs-legs-electricity.jpg/250px-Galvani-frogs-legs-electricity.jpg" style = "width: 200px" alt = "Frog Experiment"></img></div>

Born September 9, 1737 and died December 4, 1798, Luigi Galvani was an Italian physicist, biologist, and physician that discovered that sending electricity through muscles can cause them to move. He discovered this during a public showcase where he sent current through frog legs, causing them to convulse. From this discovery, he created a law of galvanism stating that electricity can be generated from chemical interactions in organisms.

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Michael Faraday

<img src = "https://nationalmaglab.org/media/0xroc1cd/michael-faraday.png" style = "width: 200px" alt = "Faraday"></img>

Michael Faraday was an English physicist and chemist born on September 22, 1791 and died on August 25, 1867 and the unit of capacitance (the farad) was named after him. He took the works of other physicists and combined them into laws and equations that describe them like Faraday's Law and the Faraday Effect as well as discovering electromagnetic induction and benzene.

The **Faraday Effect** is a property of magnetic fields that causes it to polarize and distort light.

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Nikola Tesla

<img src = "https://nationalmaglab.org/media/qtxbzab5/nikola-tesla.png" style = "width: 200px" alt = "Tesla"></img>

Born on July 10, 1856 and died January 7, 1943, Nikola Tesla was an American engineer and inventer who contributed massively towards modern electrical systems and the use of AC current as well as the invention of induction motors and tesla coils.

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

### Thomas Edison

<img src = "https://upload.wikimedia.org/wikipedia/commons/thumb/9/9d/Thomas_Edison2.jpg/250px-Thomas_Edison2.jpg" style = "width: 200px" alt = "Edison"></img>

Thomas Edison, born February 11, 1847 and died October 18, 1931, was an American inventor credited for the invention of the phonograph, light bulbs, and motion pictures.

<div style="break-after: page; page-break-after: always; height: 1px;"></div>

## Section 4 : Practice Problems and Tests

<div style="break-after: page; page-break-after: always; height: 1px;"></div>
