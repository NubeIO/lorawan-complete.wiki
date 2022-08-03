# Steps to upgrade LoRaWAN install from v2.2.1

## Changes after 2.2.1
- Script files are now located inside `/home/pi/scripts/`.
- Reset usb script changed. Now requires `/home/pi/scripts/reset-usb-all.sh` which depends on RC model.
- Mosquitto now locked down and depends on Docker. Files get automatically updated during install.

---
## Steps

1. [Backup all the devices](https://github.com/NubeIO/lorawan-complete/wiki/Backup-Restore-Between-Upgrades) (_Note this is not a proper lorawan backup but only a device dump_)

2. Make sure you have the script `/home/pi/scripts/reset-usb-all.sh`

    A different script is required for either RC's or RC-IO's.  
    Copy **_ALL_** script files from [rubix-pi-image/scripts/<YOUR_MODEL>](https://github.com/NubeIO/rubix-pi-image/tree/main/scripts) into `/home/pi/scripts/`. Make sure you copy them _OUT_ of the model folder into the base scripts folder.  
    (i.e. `rubix-pi-image/scripts/RC/reset-usb-all.sh` -> `/home/pi/scripts/reset-usb-all.sh`)

3. Install as normal

4. [Restore all the devices](https://github.com/NubeIO/lorawan-complete/wiki/Backup-Restore-Between-Upgrades)