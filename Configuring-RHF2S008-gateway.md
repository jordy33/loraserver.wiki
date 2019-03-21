### Configuring RHF2S008 gateway

**Login**

```
ssh rxhf@your_ip_address
Username: rxhf 
Password: risinghf
```

Add fine stamp on packet formarder
```
sudo vim /opt/risinghf/pktfwd/local_conf.json
```
Add de last line:
```
{
    "gateway_conf": {
        "gateway_ID": "b827ebFFFE764343",
        "server_address": "localhost",
        "serv_port_up": 1680,
        "serv_port_down": 1680,
        "gps_tty_path": "/dev/serial1"
    }
}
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
        "serv_port_up": 1680,
        "serv_port_down": 1680,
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
Check service
```
/opt/risinghf/pktfwd
sudo ./pktfwd.sh
```
Exit and...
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

### Programming RHF3M076B modem:
```
Delete channel command:

AT+CH=1, 0
AT+CH=2, 0
AT+CH=3, 0
...
AT+CH=71, 0
Configure 7 channels to the Radio with the following commands:

AT+CH=0, 902.3,DR0,DR3
AT+CH=1, 902.5,DR0,DR3
AT+CH=2, 902.7,DR0,DR3
AT+CH=3, 902.9,DR0,DR3
AT+CH=4, 903.1,DR0,DR3
AT+CH=5, 903.3,DR0,DR3
AT+CH=6, 903.5,DR0,DR3
AT+CH=7, 903.7,DR0,DR3
```
### For testing other bands (Ch56-63)
```
sudo ln -sf global_conf_us915_ch56-63_71.json global_conf.json
```
Channels:
```
channel56: 913500000 hzmin_dr0max_dr3
channel57: 913700000 hzmin_dr0max_dr3
channel58: 913900000 hzmin_dr0max_dr3
channel59: 914100000 hzmin_dr0max_dr3
channel60: 914300000 hzmin_dr0max_dr3
channel61: 914500000 hzmin_dr0max_dr3
channel62: 914700000 hzmin_dr0max_dr3
channel63: 914900000 hzmin_dr0max_dr3
channel64: 903000000 hzmin_dr4max_dr4
channel65: 904600000 hzmin_dr4max_dr4
```
```
"SX1301_conf": {
        "lorawan_public": true,
        "clksrc": 1,
        "antenna_gain": 0,
        "radio_0": {
            "enable": true,
            "type": "SX1257",
            "freq": 913900000,
            "rssi_offset": -166.0,
            "tx_enable": true,
            "tx_freq_min": 902000000,
            "tx_freq_max": 928000000
        },
        "radio_1": {
            "enable": true,
            "type": "SX1257",
            "freq": 914600000,
            "rssi_offset": -166.0,
            "tx_enable": false
        },
```
Programming the RHF3M076B modem:
```
Delete channel command:

AT+CH=1, 0
AT+CH=2, 0
AT+CH=3, 0
...
AT+CH=71, 0
Configure 7 channels to the Radio with the following commands:

AT+CH=0, 913.5,DR0,DR3
AT+CH=1, 913.7,DR0,DR3
AT+CH=2, 913.9,DR0,DR3
AT+CH=3, 914.1,DR0,DR3
AT+CH=4, 914.3,DR0,DR3
AT+CH=5, 914.5,DR0,DR3
AT+CH=6, 914.7,DR0,DR3
AT+CH=7, 914.9,DR0,DR3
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

The LoRa Server project provides pre-compiled binaries packaged as Debian (.deb) packages. In order to activate this repository, execute the following commands:
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 1CE2AFD36DBCCA00
sudo echo "deb https://artifacts.loraserver.io/packages/2.x/deb stable main" | sudo tee /etc/apt/sources.list.d/loraserver.list
sudo apt-get update
```
Install LoRa Gateway Bridge
```
sudo apt-get install lora-gateway-bridge
```
Result:
```
---------------------------------------------------------------------------------
A sample configuration file has been copied to: /etc/lora-gateway-bridge/lora-gateway-bridge.toml
After setting the correct values, run the following command to start lora-gateway-bridge:

$ sudo systemctl start lora-gateway-bridge
---------------------------------------------------------------------------------
```

### Starting LoRa Gateway Bridge
How you need to (re)start and stop LoRa Gateway Bridge depends on if your platform uses systemd or init.d.
**systemd**
```
sudo systemctl [start|stop|restart|status] lora-gateway-bridge
```
**init.d**
```
sudo /etc/init.d/lora-gateway-bridge [start|stop|restart|status]
```

### LoRa Gateway log output
Now you’ve setup LoRa Gateway Bridge and your gateway is configured to forward it’s data to it, it is a good time to verify that data is actually comming in. This can be done by looking at the LoRa Gateway Bridge log output.

Like the previous step, which command you need to use for viewing the log output depends on if your distribution uses init.d or systemd.

**init.d**

All logs are written to _/var/log/lora-gateway-bridge/lora-gateway-bridge.log. To view and follow this logfile:_

```
tail -f /var/log/lora-gateway-bridge/lora-gateway-bridge.log
```
**systemd**
```
journalctl -u lora-gateway-bridge -f -n 50
```