# Steps to integrate Xandar Kardian (XK) sensors into Chirpstack
## Xandar Kardian People Counting Sensor
### Prerequisites
1. Connect the Xandar Kardian People Counting Sensor into the Xandar Kardian gateway (GW) as described in the installation manual https://www.xkcorp.com/company/manuals-and-datasheet/

2. Make sure the GW is receiving signals from the connected sensor(s). You can verify this from the GW Radar tab. The Application number, Serial Number and data from the sensor(s) are visible on the tab.

3. Take note of the GW EUI number and the GW product code or model number. You may use the product code or model number for naming purposes.

4. Secure a copy of the Javascript codec code from Xandar Kardian.


### Steps
1. Login into Chirpstack.

2. Create a gateway profile for Xandar Kardian GW.

Use the following settings. Make sure to enable the channels from 8-15.
```
Name: <your desired name for the gateway profile, e.g. au915-1>
Stats interval (seconds): 30
Enabled channels: 8, 9, 10, 11, 12, 13, 14, 15
```

3. Create a gateway using the gateway profile created in Step#2. You should have already created a service profile prior to this step. In the service profile make sure the "Add gateway meta-data" option is ticked.

4. Create a device profile for Xandar Kardian devices.

Use the following settings. Leave the default values if not included below.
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

5. Create an application instance if you have not created one. Select the service profile from Step#3.

6. Open the application instance you created in Step#5. Switch to DEVICES tab.
