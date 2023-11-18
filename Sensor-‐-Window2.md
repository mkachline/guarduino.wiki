"Window2" uses a "reed switch" sensor which monitors both "no" and "nc" pins. Window2 devices present in HomeAssistant with one of four status. The intent of this 2 wire sensor is to know FOR SURE that the window is open, or closed, or "something else."
<br/>
<a href="https://github.com/mkachline/guarduino/blob/main/images/window2.jpg"><img src="https://github.com/mkachline/guarduino/blob/main/images/window2.jpg" alt="drawing" height=180 /></a>

## Notes
* "Window2" and "Door2" are similar, only differing by icons used.


## Relevant Code
`baseSensor allSensors[] = {
      /* ... */
      {window2, 22, 23},
      {window2, 24, 25},
      {window2, 26, 27},
      /* ... */
}
`

| Icon           | Pin 1 / "NO" / blue | Pin 2 / "NC" / yellow | Notes |
| -------------  | -----------------------|------------- |------ |
| mdi:window-open | 5v (high)              | 0v (low)     |       |
| mdi:window-closed | 0v (low)              | 5v (high)   |       |
| mdi:alert-circle-outline  | 5v (high)              | 5v (high)   | Wiring or Pin Setup Issue. |
| mdi:power-plug-off        | 0v (low)              | 0v (low)   | No Power. |


