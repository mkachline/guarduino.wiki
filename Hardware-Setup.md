Hardware will come in three basic forms:

* Arduino and related items.
* Sensors and Switches
* Wiring


# Recommended Hardware
* Arduino Mega (or compatible) board
* Ethernet shield
* Breadboard
* "Project Board" capable of holding your breadboard and arduino.
* 4 wire alarm wire
* 47k Resistors
* "Dupont style" male pins, mostly "2 pin" casings, and some "1 pin" casings.
* Decent pair of wire strippers


# Wiring Conventions
* Use "red" for "+5 volts"
* Use "black" for ground
* Use "yellow" for "Pin 1"
* Use "blue" for "Pin 2"
* Unless otherwise mentioned, EVERY pin should be "pulled down" to ground with a resistor (details further down.)
* You should never need to plug an "alarm wire" directly into the arduino. Always "pass through" the breadboard.
* Unless otherwise mentioned, EVERY resistor will be a 47k Ohm resistor


# "Pulling Down" Wires
This process ensures that the pin will always read 0 UNLESS a sufficiently strong current is passed through. Without "pull downs", you will get random readings.

