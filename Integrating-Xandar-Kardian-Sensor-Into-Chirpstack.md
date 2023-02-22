# Steps to integrate Xandar Kardian (XK) sensors into Chirpstack
## Xandar Kardian People Counting Sensor
### Prerequisites
1. Connect the Xandar Kardian People Counting Sensor into the Xandar Kardian gateway (GW) as described in the installation manual https://www.xkcorp.com/company/manuals-and-datasheet/

2. Make sure the GW is receiving signals from the connected sensor(s). You can verify this from the GW Radar tab. The Application number, Serial Number and data from the sensor(s) are visible on the tab.

3. Secure a copy of the Javascript codec code from Xandar Kardian.

### Steps
1. Login into Chirpstack.

2. Create a gateway profile for Xandar Kardian GW.

Use the following settings. Make sure to enable the channels from 8-15.
```
Name: <your desired name for the gateway profile, e.g. au915-1>
Stats interval (seconds): 30
Enabled channels: 8, 9, 10, 11, 12, 13, 14, 15
```

3. Create a gateway using the gateway profile created in Step#2. You should have created a service profile which is needed in this step. In the service profile make sure the "Add gateway meta-data" option is ticked.

4. Create a device profile for Xandar Kardian devices.

Use the following settings. Leave the default values if not included.
```
General:
  - Device profile name: <your desired name for the device profile, e.g. XK300>
  - LoRaWAN MAC version: 1.0.3
  - LoRaWAN Regional Parameters revision: B

JOIN (OTAA / BP):
  - Device supports OTAA: Checked

CODEC:
  - Decode JS codec code: <copy and paste the decode JS codec code from XK>
  - Encode JS codec code: <copy and paste the encode JS codec code from XK>
```

5. 
