"Door2" uses a "reed switch" sensor which has both "no" and "nc" pins wired. Door2 devices present in HomeAssistant with "door open" and 'door closed" icons.


`
baseSensor allSensors[] = {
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
| mdi:alert-circle-outline  | 5v (high)              | 5v (high)   | Check your wiring. |
| mdi:power-plug-off        | 0v (low)              | 0v (low)   | Is there power anywhere on the reed switch? |


