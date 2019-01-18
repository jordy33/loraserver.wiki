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

Installing Postgresql
```
sudo apt-get install postgresql
```

Installing Redis Database
```
sudo apt-get install redis-server
```

### Postgres Creating an user and database
LoRa Server needs its own database. 
To create a new database, start the PostgreSQL prompt as the postgres user:
```
sudo -u postgres psql
```

Within the the PostgreSQL prompt, enter the following queries:
```
-- create the loraserver_ns user with password 'dbpassword'
create role loraserver_ns with login password 'dbpassword';

-- create the loraserver_ns database
create database loraserver_ns with owner loraserver_ns;

-- exit the prompt
\q
```