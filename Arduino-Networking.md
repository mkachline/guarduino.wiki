Some basic notes about setting up network connectivity for Guarduino.


# Guarduino Networking
* Guarduino uses the standard Arduino "Ethernet" library.
* Guarduino discovers it's IP address via DHCP.
* Guarduino only "sends", it does not listen on any port.
* You should specify a MAC address before you compile your guardino.
* Ideally, in your DHCP server, you've setup a static DHCP lease for your Guarduino's MAC address.
* Guarduino will report it's IP address as part of the "Device details" in HomeAssistant.


# Mosquitto aka "MQTT" Networking
* Guarduino connects to your MQTT by IP address only.
* Your MQTT server must have a static IP address.
* Your MQTT server must be listening on (unencrypted) port 1883
