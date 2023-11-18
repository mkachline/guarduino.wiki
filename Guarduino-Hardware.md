You will start with an Arduino "Mega", and a breadboard. If you're using this for a home security system, chances are REALLY good you'll want to package everything together in a single "project board" as well.
<br/>
<img src="https://github.com/mkachline/guarduino/blob/main/images/guarduino.jpg" alt="drawing" height=320 />

## What to Buy
* [Arduino "Mega" or equivalent](https://www.amazon.com/dp/B01H4ZLZLQ)
* [Arduino Ethernet Shield](https://www.amazon.com/dp/B00AXVX5D0)
* [Arduino Project Board with Breadboard](https://www.amazon.com/dp/B083FPHRVW)

## Wiring the Guarduino to Breadboard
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

## "Pulling Down" Sensors
This process ensures that the pin will always read 0 UNLESS a sufficiently strong current is passed through. Without "pull downs", you will get random readings.
<br/>
<img src="https://github.com/mkachline/guarduino/blob/main/images/pulldowns.jpg" alt="drawing" height=320 />