# Steps to integrate Xandar Kardian sensors into Chirpstack
## Xandar Kardian People Counting Sensor
### Prerequisites
1. Connect the Xandar Kardian People Counting Sensor into the Xandar Kardian gateway (GW) as described in the installation manual https://www.xkcorp.com/company/manuals-and-datasheet/

2. Make sure the GW is receiving signals from the connected sensor(s). You can verify this from the GW Radar tab. The Application number, Serial Number and data from the sensor(s) are visible on the tab.

3. Secure a copy of the Javascript codec code from Xandar Kardian.

### Steps
1. Login into Chirpstack.

2. Create a device profile for Xandar Kardian sensor.

Use the following settings.
```
General:
JOIN (OTAA / BP):
CODEC:
```

3. 
