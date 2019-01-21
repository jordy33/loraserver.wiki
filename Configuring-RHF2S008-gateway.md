### Configuring RHF2S008 gateway

**Login**

```
ssh rxhf@your_ip_address
Username: rxhf 
Password: risinghf
```
```
cd /opt/risinghf/pktfwd
```

Edit global_conf_us915.json:

```
    "SX1301_conf": {
        "lorawan_public": true,
        "clksrc": 1,
        "antenna_gain": 0,
        "radio_0": {
            "enable": true,
            "type": "SX1257",
            "freq": 902700000,
            "rssi_offset": -166.0,
            "tx_enable": true,
            "tx_freq_min": 902000000,
            "tx_freq_max": 928000000
        },
        "radio_1": {
            "enable": true,
            "type": "SX1257",
            "freq": 903400000,
            "rssi_offset": -166.0,
            "tx_enable": false
        },

        // SX1301 MultiSF, standard LoRa and FSK channels
        "chan_multiSF_0": { "enable": true, "radio": 0, "if": -400000 },
        "chan_multiSF_1": { "enable": true, "radio": 0, "if": -200000 },
        "chan_multiSF_2": { "enable": true, "radio": 0, "if": 0 },
        "chan_multiSF_3": { "enable": true, "radio": 0, "if": 200000 },
        "chan_multiSF_4": { "enable": true, "radio": 1, "if": -300000 },
        "chan_multiSF_5": { "enable": true, "radio": 1, "if": -100000 },
        "chan_multiSF_6": { "enable": true, "radio": 1, "if": 100000 },
        "chan_multiSF_7": { "enable": true, "radio": 1, "if": 300000 },
        "chan_Lora_std":  { "enable": true, "radio": 0, "if": 300000, "bandwidth": 500000, "spread_factor": 8 },
        "chan_FSK":       { "enable": false, "radio": 1, "if": 300000,  "bandwidth": 125000, "datarate": 50000 },

        // RHF0M301-915
        "tx_lut_0":  { "rf_power": -2, "dig_gain": 0, "mix_gain": 15, "pa_gain": 0 },
        "tx_lut_1":  { "rf_power": 1,  "dig_gain": 0, "mix_gain": 8,  "pa_gain": 1 },
        "tx_lut_2":  { "rf_power": 4,  "dig_gain": 0, "mix_gain": 10, "pa_gain": 1 },
        "tx_lut_3":  { "rf_power": 6,  "dig_gain": 0, "mix_gain": 12, "pa_gain": 1 },
        "tx_lut_4":  { "rf_power": 7,  "dig_gain": 0, "mix_gain": 13, "pa_gain": 1 },
        "tx_lut_5":  { "rf_power": 8,  "dig_gain": 0, "mix_gain": 8,  "pa_gain": 2 },
        "tx_lut_6":  { "rf_power": 10, "dig_gain": 0, "mix_gain": 9,  "pa_gain": 2 },
        "tx_lut_7":  { "rf_power": 11, "dig_gain": 0, "mix_gain": 10, "pa_gain": 2 },
        "tx_lut_8":  { "rf_power": 13, "dig_gain": 0, "mix_gain": 11, "pa_gain": 2 },
        "tx_lut_9":  { "rf_power": 14, "dig_gain": 0, "mix_gain": 12, "pa_gain": 2 },
        "tx_lut_10": { "rf_power": 15, "dig_gain": 0, "mix_gain": 15, "pa_gain": 2 },
        "tx_lut_11": { "rf_power": 17, "dig_gain": 0, "mix_gain": 8,  "pa_gain": 3 },
        "tx_lut_12": { "rf_power": 19, "dig_gain": 0, "mix_gain": 9,  "pa_gain": 3 },
        "tx_lut_13": { "rf_power": 20, "dig_gain": 0, "mix_gain": 10, "pa_gain": 3 },
        "tx_lut_14": { "rf_power": 22, "dig_gain": 0, "mix_gain": 12, "pa_gain": 3 },
        "tx_lut_15": { "rf_power": 24, "dig_gain": 0, "mix_gain": 14, "pa_gain": 3 }
    },
"gateway_conf": {
        "gateway_ID": "AA555A0000000000",
        /* change with default server address/ports, or overwrite in local_conf.json */
        "server_address": "localhost",
        "serv_port_up": 1700,
        "serv_port_down": 1700,
        /* adjust the following parameters for your network */
        "keepalive_interval": 10,
        "stat_interval": 30,
        "push_timeout_ms": 100,
        /* forward only valid packets */
        "forward_crc_valid": true,
        "forward_crc_error": false,
        "forward_crc_disabled": false
    }
}
```

Create link to change configuration:
```
sudo ln -sf global_conf_us915.json global_conf.json
```
Enable service and start:
```
sudo systemctl enable pktfwd
sudo systemctl restart pktfwd
```

Check Status:
```
sudo systemctl status pktfwd
```
Result:
```
● pktfwd.service - packet forwarder
   Loaded: loaded (/lib/systemd/system/pktfwd.service; enabled)
   Active: active (running) since Mon 2019-01-21 18:56:12 UTC; 9s ago
 Main PID: 28186 (pktfwd.sh)
   CGroup: /system.slice/pktfwd.service
           ├─28186 /bin/bash /opt/risinghf/pktfwd/pktfwd.sh
           └─28212 ./pktfwdbin

Jan 21 18:56:12 rhf2s008 systemd[1]: Started packet forwarder.
Jan 21 18:56:12 rhf2s008 pktfwd.sh[28186]: Gateway_ID set to b827ebFFFE764343
Jan 21 18:56:12 rhf2s008 pktfwd.sh[28186]: Gateway reset successfully
Jan 21 18:56:12 rhf2s008 pktfwd.sh[28186]: Packet_forwarder V1 protocol selected
```

Reverse
```
-----------
[sudo] password for rxhf: 
● pktfwd.service - packet forwarder
   Loaded: loaded (/lib/systemd/system/pktfwd.service; disabled)
   Active: inactive (dead)

-----------
[Unit]
Description=packet forwarder
Wants=network-online.target
After=network-online.target

[Service]
Restart=always
RestartSec=5
WorkingDirectory=/opt/risinghf/pktfwd/
ExecStart=/opt/risinghf/pktfwd/pktfwd.sh
ExecStopPost=/usr/local/sbin/gwrst

[Install]
WantedBy=multi-user.target

-----

/opt/risinghf/pktfwd/global_conf_us915.json 

-----
```
### Installing MQTT:
First things first, update your packages.
```
sudo apt-get update
sudo apt-get upgrade
```
Now, you need to add the Mosquitto repository. Enter the following commands.
```
sudo wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key
sudo apt-key add mosquitto-repo.gpg.key
sudo rm mosquitto-repo.gpg.key
```
Next, make the repository available to apt-get. First we need to change to the apt sources list directory.
```	
cd /etc/apt/sources.list.d/
```
Now install the packages list for your Jessie of Raspbian.
```	
sudo wget http://repo.mosquitto.org/debian/mosquitto-jessie.list
```
Now update apt information and install Mosquitto.
```
sudo apt-get update
sudo apt-get install mosquitto mosquitto-clients
```

### Installing gateway:

```
rxhf@rhf2s008:/usr/bin $ sudo apt-get install lora-gateway-bridge
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  lora-gateway-bridge
0 upgraded, 1 newly installed, 0 to remove and 139 not upgraded.
Need to get 4,038 kB of archives.
After this operation, 9,857 kB of additional disk space will be used.
Get:1 https://artifacts.loraserver.io/packages/2.x/deb/ stable/main lora-gateway-bridge armhf 2.6.2 [4,038 kB]
Fetched 4,038 kB in 4s (838 kB/s)                  
Selecting previously unselected package lora-gateway-bridge.
(Reading database ... 34244 files and directories currently installed.)
Preparing to unpack .../lora-gateway-bridge_2.6.2_armhf.deb ...
Unpacking lora-gateway-bridge (2.6.2) ...
Setting up lora-gateway-bridge (2.6.2) ...




---------------------------------------------------------------------------------
A sample configuration file has been copied to: /etc/lora-gateway-bridge/lora-gateway-bridge.toml
After setting the correct values, run the following command to start lora-gateway-bridge:

$ sudo systemctl start lora-gateway-bridge
---------------------------------------------------------------------------------




Created symlink from /etc/systemd/system/multi-user.target.wants/lora-gateway-bridge.service to /lib/systemd/system/lora-gateway-bridge.service.
```