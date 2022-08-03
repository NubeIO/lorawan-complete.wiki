# Steps to upgrade LoRaWAN install from v1.2.1

**Notes:**
- Remember the mqtt uplink topic changes:
    ```
    application/+/device/a81758fffe069a87/event/up
    ```

---
1. [Backup all the devices](https://github.com/NubeIO/lorawan-complete/wiki/Backup-Restore-Between-Upgrades) (_Note this is not a proper lorawan backup but only a device dump_)

(Copy each line in code sections individually to execute)

2. Remove old version
    ```
    cd lorawan-complete-1.2.1/

    sudo bash uninstall.sh

    docker images -a | awk '{ print $1,$2 }' | grep postgres | awk '{print $1":"$2 }' | xargs -I {} docker rmi {} && docker images -a | awk '{ print $1,$2 }' | grep redis | awk '{print $1":"$2 }' | xargs -I {} docker rmi {} && docker images -a | awk '{ print $1,$2 }' | grep mosquitto | awk '{print $1":"$2 }' | xargs -I {} docker rmi {}

    cd ..

    sudo rm -r lorawan-complete-1.2.1/ lorawan-complete-1.2.1.zip
    ```

3. Update Docker
    ```
    sudo apt update && sudo apt --only-upgrade install containerd.io docker docker-ce docker-ce-cli docker-compose
    ```

4. Update scripts. Follow [update-from-2.2.1](https://github.com/NubeIO/lorawan-complete/wiki/Update-from-2.2.1)

5. Download and prep new version
    
    One liner available [here](https://github.com/NubeIO/lorawan-complete/blob/master/README.md#download)

    OR:

    Fill out version first first command (i.e. x.x.x -> 2.3.1)
    ```
    export LORAWAN_VERSION=x.x.x
    ```
    ```
    wget https://github.com/NubeIO/lorawan-complete/archive/refs/tags/v$LORAWAN_VERSION.zip

    wget https://github.com/NubeIO/lorawan-complete/releases/download/v$LORAWAN_VERSION/docker-builds.zip

    unzip v$LORAWAN_VERSION.zip

    unzip docker-builds.zip -d lorawan-complete-$LORAWAN_VERSION/docker-build && sudo rm docker-builds.zip

    cd lorawan-complete-$LORAWAN_VERSION/
    ```

6. Install as normal
    ```
    sudo bash install-gateway-rak2247.sh -h
    OR
    sudo bash install-gateway-pico.sh -h
    ```
    Don't forget to set the server password (-p) and mqtt user/pass (-U/-P)
    ```
    sudo bash install-server.sh -h
    ```
7. [Restore all the devices](https://github.com/NubeIO/lorawan-complete/wiki/Backup-Restore-Between-Upgrades)
