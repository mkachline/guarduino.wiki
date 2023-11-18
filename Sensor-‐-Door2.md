"Door2" uses a "reed switch" sensor which monitors both "no" and "nc" pins. Door2 devices present in HomeAssistant with one of four status. The intent of this 2 wire sensor is to know FOR SURE that the door is open, or closed, or "something else."
<br/>
<a href="https://github.com/mkachline/guarduino/blob/main/images/door2.jpg"><img src="https://github.com/mkachline/guarduino/blob/main/images/door2.jpg" alt="drawing" height=180 /></a>

## Notes
* "door2" and "window2" use the same code, just different icons.
* Guarduino also provides a "garagedoor2" sensortype which only differs in the icons used.
* Detecting door and window events is quite quick. See notes regarding Guarduino polling intervals.

## Relevant Code
`baseSensor allSensors[] = {
      /* ... */
      {door2, 22, 23},
      {door2, 24, 25},
      {door2, 26, 27},
      /* ... */
}
`

| Icon           | Pin 1 / "NO" / blue | Pin 2 / "NC" / yellow | Notes |
| -------------  | -----------------------|------------- |------ |
| mdi:door-open | 5v (high)              | 0v (low)     |       |
| mdi:door-closed | 0v (low)              | 5v (high)   |       |
| mdi:alert-circle-outline  | 5v (high)              | 5v (high)   | Wiring or Pin Setup Issue. |
| mdi:power-plug-off        | 0v (low)              | 0v (low)   | No Power. |


