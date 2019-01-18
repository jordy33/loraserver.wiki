### Installing LoRa Server Ubuntu

```
sudo apt-add-repository ppa:mosquitto-dev/mosquitto-ppa 
sudo apt-get update
sudo apt-get install mosquitto
sudo apt-get install mosquitto-clients
```

Test Mosquitto
```
mosquitto_sub -v -h localhost -p 1883 -t '#'

mosquitto_pub -h localhost -t test -m "hello world"
mosquitto_pub -h 18.223.97.175 -t test -m "hello world"
```