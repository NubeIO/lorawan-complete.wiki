## Installing

If the install process is taking too long and has the dots of death, start by pausing the install script rather than killing it by pressing `Ctrl+z`. This allows you to fix the issue and resume the process otherwise you need to either reinstall OR run the `chirpstack-app-init.py` script with the correct arguments. `fg` (for _foreground_) will bring the install process back.

Check service logs
### Server
```
journalctl -u lorawan-server -f
```
Things that could be wrong:
- Incorrect MQTT credentials - All 3 apps (nw, app, gwb) will say _Authorisation failure_ or _connection refused_ or something for MQTT.
    - Edit creds in all 3 chirpstack config files OR reinstall server.
    ```
    configuration/chirpstack-application-server/chirpstack-application-server.toml
    configuration/chirpstack-network-server/chirpstack-network-server.toml
    configuration/chirpstack-gateway-bridge/chirpstack-gateway-bridge.toml
    ```
- Firewall blocking Docker - Will say unable to connect to MQTT with _io error_ or _socket error_ etc.
    - Allow 1883 through firewall (preferrably only on localhost). **TODO: add commands**
    ```
    ```
- Old Docker version - Docker logs will say _unable to create network host-gateway_ or something.
    - Update docker.
    ```
    sudo apt update && sudo apt --only-upgrade install containerd.io docker docker-ce docker-ce-cli docker-compose
    ```

Restart the service and watch the logs to see if it is resolved
```
sudo systemctl restart lorawan-server
OR
sudo systemctl restart lorawan-server && journalctl -u lorawan-server -f
```

### Gateway
```
journalctl -u lorawan-gateway -f
```
**Note**: These logs are buffered so only get flushed every x seconds or amount of logs. you will need to watch them for 30 seconds or so to see anything new come through.

Things that could be wrong:
- PicoGW/Nfuse concentrators require a reset script `reset-rj12-all.py`.
    - **Error:** `/usr/bin/python: can't open file '/home/pi/reset-rj12-all.py': [Errno 2] No such file or directory`
    - Script here: [reset-rj12-all.py](https://github.com/NubeIO/rubix-pi-image/blob/main/scripts/rubix/reset-rj12-all.py)
    - Make sure this script is in the _HOME_ dir (i.e. `/home/pi`).
    - This script had an error in it for ages on lots of RC images. One pin number was wrong. Edit it to make sure all the pin numbers match in each group.
- Have you installed the correct gateway service for the connected concentrator? **Rak** vs **Nfuse**.
- Can't connect to concentrator - Logs will say _unable to start concentrator_ or _port /dev/ttyACM0 unavailable_ or something.
    - check connection
    - try different cable or rj12 port

Restart the service and watch the logs to see if it is resolved
```
sudo systemctl restart lorawan-gateway
```


## Post Installation

**Note: ADDING SENSORS** When adding devices in OTAA mode, most devices will go through the _Adapting Data Rate_ (ADR) to determine what their transmission settings should be. This is to allow them to save power. This process can take a long time as it happens over multiple uplinks with the server sending downlinks with suggested settings.  
**If you join the sensor NOT where it is intended to be installed, it can use poor transmit settings and be out of range when you install it at it's intended location**. To fix, reset/rejoin the sensor.

**Note: CONTROLLER TIME** Controller DOES NOT require internet connection OR correct time any more. If the controller is known to not have internet and the clock is out, All time related things on the web app will appear out as the timestamps sent from the controller to the web app is relative to your browser (the web app runs locally on your browser and requests the info over REST from the controller). Make sure to either set the time OR check for recent messages under the gateway or device and ignore the _last seen_ etc info.

### No messages / uplinks received
Could be many issues:
- sensor on wrong band
- gateway locked up
- server and gateway on different bands to each other

1. Start by checking the gateway on the web app
2. how long ago was it seen? **Note: this could be invalid test if the controller is known to have no internet and the clock is out. the controller doesn't need correct time to work but it will show as incorrect or behind on your browser**
3. If not seen for a while (and time on controller is correct), restart the gateway service and see if it shows as seen recently on the server.
4. If it has been seen or time is out check the recently received messages. How old are the last messages? Open in new tab, **CLEAR the message list** and leave open for a while to see if any messages come through.
5. If messages, check their datarate settings and RSSI. For datarate, A high spreading factor (`SF`) means the sensor could be on it's range limits. The normal low SF is SF7, high is SF12 and is generally pretty bad for the battery life. Keep in mind that on joining it could send a few high SF's before it settles on a better one so wait a while before concluding.

```
sudo systemctl restart lorawan-gateway
```
Or restart through platform

If this fixes it, it might be a good idea to add a cron job to restart the gateway periodically.
```
sudo contab -e
```

```
0/30 * * * * systemctl restart lorawan-gateway
```

### No MQTT messages

Data is coming through on the server BUT no data is coming through on your side over MQTT (i.e. wires, node-red).

Check the topic:
```
application/<app_ID>/device/<device_EUI>/event/up
 i.e.
application/+/device/a81758fffe069a87/event/up
```
1. Check your device EUI is correct.
1. If the server has been installed poorly or messed with the application ID could be different.
    - Go to the web app and check what number is next to the application (normally _default_)

### Gateway Not Seen
Could be caused by the following:
- Reinstalling gateway
- Installing server before gateway
- Errors while installing gateway and installing server after without realising
- Etc.
1. Check gateway is added to server and has correct `Gateway Id`. Get the GW Id with:
    1. if gateway is running
    ```
    journalctl -u lorawan-gateway.service | grep "gateway MAC address" | awk 'NF>1{print $NF}'
    ```
    2. OR
    (assuming inside `lorawan-complete-x.x.x/`)
    ```
    cat gateway/pico/pkt_fwd/global_conf.json | grep "gateway_ID"
    or
    cat gateway/rak/packet_forwarder/lora_pkt_fwd/global_conf.json | grep "gateway_ID"
    ```

#### Check what gateway is installed
assuming inside `lorawan-complete-x.x.x/`
```
ls gateway/
```


## Updating

### Certificate Expired
**Error Examples:**  
```
pi@raspberrypi:~ $ sudo apt update
Ign:1 https://download.docker.com/linux/raspbian buster InRelease
Err:2 https://download.docker.com/linux/raspbian buster Release                                                       
  Certificate verification failed: The certificate is NOT trusted. The certificate issuer is unknown. The certificate chain uses expired certificate.  Could not handshake: Error in the certificate verification. [IP: 18.67.111.89 443]
Ign:3 https://deb.nodesource.com/node_14.x buster InRelease                                                           
Err:4 https://deb.nodesource.com/node_14.x buster Release                                                             
  Certificate verification failed: The certificate is NOT trusted. The certificate issuer is unknown. The certificate chain uses expired certificate.  Could not handshake: Error in the certificate verification. [IP: 23.48.250.24 443]
0% [Connecting to edgeportal.det.nsw.edu.au (10.254.254.254)]
```
```
pi@raspberrypi:~ $ wget https://github.com/NubeIO/lorawan-complete/archive/refs/tags/v$LORAWAN_VERSION.zip
--2022-06-15 10:02:34--  https://github.com/NubeIO/lorawan-complete/archive/refs/tags/v2.2.1.zip
Resolving github.com (github.com)... 13.236.229.21
Connecting to github.com (github.com)|13.236.229.21|:443... connected.
ERROR: The certificate of ‘github.com’ is not trusted.
ERROR: The certificate of ‘github.com’ doesn't have a known issuer.
ERROR: The certificate of ‘github.com’ has expired.
```

**Fix:** You are probably connected to a different restricted network like a school
1. Check which interface to disable with 
    ```
    ifconfig
    ```
2. Disable interface
    ```
    sudo ifconfig <interface> down
    sudo systemctl restart networking.service systemd-networkd.service systemd-resolved.service
    sudo apt update
    ```
5. continue with what you were doing
...
6. Re-enable other network and reboot
    ```
    sudo ifconfig <interface> up
    sudo reboot
    ```

## Device Issues

### Not joining
Check the "Device Data" tab under a device to check for errors. Possible errors:
- `"join-server returned error: response error, code: MICFailed, description: invalid mic"`  
    Means the key is most likely incorrect. Check the key matches what is read from the device.