# What to buy
* [22/4 Alarm Wire](https://www.amazon.com/dp/B0711KFHD2)
* [Dupont Wire Crimping Kit](https://www.amazon.com/Crimping-AWG23-14-Self-adjustable-Terminals-Connectors/dp/B08D34JW68/)
* [Self-Adjusting Wire Strippers](https://www.amazon.com/AmazonBasics-DS-SWP-Self-Adjusting-Wire-Stripper/dp/B07TS6KCXD)

# Guarduino to Breadboard Wiring Conventions
* All of your wires will be Dupont style, "male / male".
* Always put "Red" and "Black" wires into a "two-wire" Dupont connector.
* Wire "5v", from your Arduino, to your breadboard "red" rail.
* For Sensors, always put "yellow" and "blue" wires into a "two-wire" Dupont connector.
* For switches, OK to only use "yellow" wire and leave "blue" unused.
* red wire - Always connects to "+5 volts"
* Black wire - Always connects to "ground"
* Yellow wire - "pin 1".
* Blue wire - "pin 2".
* Unless otherwise mentioned, EVERY blue and yellow pin should be "pulled down" to ground with a 47k resistor (details further down.)


# Sensor - Breadboard Wiring Conventions
* All of your sensors will plug into the breadboard using Dupont "male" connectors.
* Always put "Red" and "Black" wires into a "two-wire" Dupont connector.
* For Sensors, always put "yellow" and "blue" wires into a "two-wire" Dupont connector.
* Red wire - Always connects to "+5 volts"
* Black wire - Always connects to "ground"
* Yellow wire - "pin 1".
* Blue wire - "pin 2".
* Unless otherwise mentioned, EVERY blue and yellow pin should be "pulled down" to ground with a 47k resistor (details further down.)



# "Pulling Down" Wires
This process ensures that the pin will always read 0 UNLESS a sufficiently strong current is passed through. Without "pull downs", you will get random readings.

