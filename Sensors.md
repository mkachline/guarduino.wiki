As of initial release, Guarduino only supports a handful of sensors. Specific details of each sensor type are found in dedicated pages in the wiki.


## What to buy (Sensor Wiring)
Regardless of the sensors you use, you'll always want these tools on hand.
* [22/4 Alarm Wire](https://www.amazon.com/dp/B0711KFHD2)
* [Dupont Wire Crimping Kit](https://www.amazon.com/Crimping-AWG23-14-Self-adjustable-Terminals-Connectors/dp/B08D34JW68/)
* [Self-Adjusting Wire Strippers](https://www.amazon.com/AmazonBasics-DS-SWP-Self-Adjusting-Wire-Stripper/dp/B07TS6KCXD)


## Sensor - Breadboard Wiring Conventions
* All of your sensors will plug into the breadboard using Dupont "male" connectors.
* Always put "Red" and "Black" wires into a "two-wire" Dupont connector.
* For Sensors, always put "yellow" and "blue" wires into a "two-wire" Dupont connector.
* Red wire - Always connects to "+5 volts"
* Black wire - Always connects to "ground"
* Yellow wire - "pin 1".
* Blue wire - "pin 2".
* Unless otherwise mentioned, EVERY blue and yellow pin should be "pulled down" to ground with a 47k resistor (details further down.)



## Guarduino "Sensors" in HomeAssistant
Guarduino presents itself as a single "device" in HomeAssistant. Each "sensor" which you configure in guarduino will present itself as an "entity" in HomeAssistant which is associated to the Guarduino device.
<br/>
Guarduino "sensors" use an entity naming convention which includes the Guarduino mac address, sensor type, and sensor pins-used.


## Sensor "No Power" Algorithm
Guarduino is written such that you can pre-configure pins to be a certain type of sensor. If guarduino observes a "no power" condition for that sensor, guarduino simply does not send data about that sensor to MQTT. This gives us two advantages...
1. You can pre-configure your Guarduino pins ahead of time, and then just "plug in" sensors as time progresses. Once you plug in new sensors, those will "just show up" in HomeAssistant.
1. If a sensor loses power, HomeAssistant will notice this condition, and mark the entity as "unavailable".

## Sensor "Polling Interval"
Guarduino is written with the intent to "collect data", "detect a change" and only THEN "send data." By doing this, Guarduino can "monitor" for changes in devices on a very fast frequency. If no changes are detected after some "timeout" time, Guarduino sends current status of all known sensors, as well as all known temperatures.
