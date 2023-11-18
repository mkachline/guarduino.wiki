"Motion2" is intended for simple "motion detection" devices which provide a "on / off" data output to them. Typical examples would be "PIR" motion sensors, "microwave" sensors, or even "laser detection" sensors.<br/>
The intent of the guarduino motion2,  is to measure both the status of "motion / quiet" as well as verify that the sensor device has power at all. It is important when you wire these devices up, that you make every effort to connect the pin2 (blue wire) to the motion sensor's "vcc in" or (if available) motion sensor's "vcc out" pin.
<br/>


## Notes
* Guarduino provides a "motion2_laser" sensortype, which differs only in icons used.



## Relevant Code
`baseSensor allSensors[] = {
      /* ... */
      {motion2, 22, 23},
      {motion2, 24, 25},
      {motion2, 26, 27},
      /* ... */
}
`

| Icon           | Pin 1 / "data" / yellow | Pin 2 / "Power Sense" / blue | Notes |
| -------------  | -----------------------|------------- |------ |
| mdi:motion-sensor | 5v (high)              | 5v (high)     | Motion detected  |
| mdi:meditation | 0v (low)              | 5v (high)   | No motion, device has power.  |
| mdi:alert-circle-outline  | 5v (high)              | 0v (high)   | Pins are probably reversed. |
| mdi:power-plug-off        | 0v (low)              | 0v (low)   | No Power. Or... "quiet" and "power sense" is not connected. |


