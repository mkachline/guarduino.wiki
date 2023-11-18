"Window2" uses a "reed switch" sensor which monitors both "no" and "nc" pins. Window2 devices present in HomeAssistant with one of four status. The intent of this 2 wire sensor is to know FOR SURE that the window is open, or closed, or "something else."
<br/>
<a href="https://github.com/mkachline/guarduino/blob/main/images/window2.jpg"><img src="https://github.com/mkachline/guarduino/blob/main/images/window2.jpg" alt="drawing" height=180 /></a>

## Notes
* This sensor can be used for devices such as PIR and Microwave sensors.
* Depending on your motion sensing hardware, your pin2 (blue) wire may need to be combined with your power (red) pin. If you do this, please connect the two at the sensor itself for better accuracy.
* If your motion sensor provides both a "data" pin AND a "power out" or "3v out" pin, use that for pin2.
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
| mdi:motion-sensor | 5v (high)              | 0v (low)     | Motion detected  |
| mdi:meditation | 0v (low)              | 5v (high)   | No motion, device has power.  |
| mdi:alert-circle-outline  | 5v (high)              | 5v (high)   | Pins are probably reversed. |
| mdi:power-plug-off        | 0v (low)              | 0v (low)   | No Power, or "quiet" and "power sense" is not connected. |


