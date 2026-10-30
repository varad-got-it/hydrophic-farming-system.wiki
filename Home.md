Mini Hydroponics Automation System (ESP32)

A low-cost hydroponics monitor and pump controller built on the ESP32. It measures air temperature, humidity, light, water level, TDS and pH, shows the readings on an OLED screen, and hosts a WiFi dashboard with live gauges that opens on any phone or laptop on the same network. The water pump is switched ON and OFF from the dashboard through a relay.

Features
-live readings: temperature, humidity, light, water level, TDS (ppm) and pH
-Web dashboard served by the ESP32 itself, with round gauges and colour zones (green, orange, red)
-Works on the local WiFi only, no internet or cloud account needed
-0.96 inch OLED with 3 pages (air and tank, water quality, status and IP address)
-Pump ON / OFF buttons on the dashboard (manual control through a relay)
-Optional manual TDS entry from a handheld TDS meter
-Alerts when the tank reads low or the pH is outside 5.5 to 6.5
-Sensors are averaged (20 samples) for steadier values
-Auto reconnect if the WiFi drops