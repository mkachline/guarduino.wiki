Some basic notes about setting up network connectivity for Guarduino.


## Guarduino Networking
* Guarduino uses the standard Arduino "Ethernet" library.
* Guarduino discovers it's IP address via DHCP.
* If you plan to use multiple guarduinos on the same network, you may need to set a different MAC address in guarduino.ino.
* Ideally, in your DHCP server, you've setup a static DHCP lease for your Guarduino's MAC address.
* Guarduino will report it's IP address as part of the "Device details" in HomeAssistant.
* Guarduino has no remote "control", "monitor" or "status" capabilities.


## Mosquitto aka "MQTT" Networking
* Guarduino connects to your MQTT by IP address only.
* Your MQTT server must have a static IP address.
* Your MQTT server must be listening on (unencrypted) port 1883
