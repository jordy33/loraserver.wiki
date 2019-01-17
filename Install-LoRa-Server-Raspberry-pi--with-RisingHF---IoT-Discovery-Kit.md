Installation

* Download one of the provided SD Card images from [[here](https://artifacts.loraserver.io/downloads/lora-gateway-os/raspberrypi/raspberrypi3/2.0.0test1/)]
The following images are provided:

1. lora-gateway-os-base
2. lora-gateway-os-full

* Flash the SD Card image using for example Etcher [[here](https://www.balena.io/etcher/)] on a SD Card.

lora-gateway-os-full
Features
The lora-gateway-os-full image provides all the components needed for a full LoRa Server + LoRa App Server environment running on the gateway. It is intended for getting started with LoRaWAN, the LoRa Server project or for small deployments.

It comes with the following services pre-installed:

Monit
Monit is a daemon for monitoring services. It automatically restarts a service when it has crashed. Especially for Raspberry Pi 3 based gateways, this is useful as it sometimes takes a couple of attempts to start the Semtech packet-forwarder.

Semtech packet-forwarder
The Semtech packet-forwarder handles the interaction with the LoRa concentrator chipset.

LoRa Gateway Bridge
The LoRa Gateway Bridge abstracts the Semtech packet-forwarder UDP data into MQTT messages.

LoRa Server
LoRa Server provides a LoRaWAN network-server.

LoRa (App) Server
LoRa App Server provides a LoRaWAN application-server and web-interface for managing the gateway, applications and devices.

First use
Important: The lora-gateway-os-full image will setup the PostgreSQL on its first boot. This could take a couple of minutes and during this time, the gateway will be less responsive!

After booting the gateway, you need to login using SSH. When the IP of your gateway is 192.168.1.5:

ssh admin@192.168.1.5
The default username is admin, the default password is admin.

This will prompt the following message:

    __          ____        _____                             _
   / /   ____  / __ \____ _/ ___/___  ______   _____  _____  (_)___
  / /   / __ \/ /_/ / __ `/\__ \/ _ \/ ___/ | / / _ \/ ___/ / / __ \
 / /___/ /_/ / _, _/ /_/ /___/ /  __/ /   | |/ /  __/ /  _ / / /_/ /
/_____/\____/_/ |_|\__,_//____/\___/_/    |___/\___/_/  (_)_/\____/

        documentation and copyright information: www.loraserver.io


First You must execute the sudo **gateway-config** to configure the channel-configuration that the gateway must use. The initial password is: admin

The screen will display:

![](https://github.com/jordy33/loraserver/blob/master/images/01.config.png?raw=true)

You must set new password. And set LoRa concentrator shield. (Select Rising HF). And US 915 Frequency.
Restart all Services and Resize FS.

Once boot, login with admin and the new password.

The you must start all services with the following command:

```
sudo monit start all
```

### Managing services
All services can be monitored, (re)started and stopped using Monit. Examples:

```
# show monit status
sudo monit status

# start all services
sudo monit start all

# stop all services
sudo monit stop all

# start lora-gateway-bridge
sudo monit start lora-gateway-bridge

# stop lora-gateway-bridge
sudo monit stop lora-gateway-bridge
```

After all components are installed, you should be able to navigate to the LoRa App Server web-interface.
```
http:// http://localhost:8080/
```
