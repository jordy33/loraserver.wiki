### Installing LoRa Server Ubuntu

```
sudo apt-add-repository ppa:mosquitto-dev/mosquitto-ppa 
sudo apt-get update
sudo apt-get install mosquitto
sudo apt-get install mosquitto-clients
```

### Test Mosquitto
```
mosquitto_sub -v -h localhost -p 1883 -t '#'

mosquitto_pub -h localhost -t test -m "hello world"
mosquitto_pub -h 18.223.97.175 -t test -m "hello world"
```

### Installing Postgresql
```
sudo apt-get install postgresql
```

### Installing Redis Database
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
-- create the loraserver_ns user with password 'loraserver_ns'
create role loraserver_ns with login password 'loraserver_ns';

-- create the loraserver_ns database
create database loraserver_ns with owner loraserver_ns;

-- exit the prompt
\q
```

### To verify if the user and database have been setup correctly, try to connect to it:
```
psql -h localhost -U loraserver_ns -W loraserver_ns
```

### LoRa Server Debian repository
The LoRa Server project provides pre-compiled binaries packaged as Debian (.deb) packages. In order to activate this repository, execute the following commands:
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 1CE2AFD36DBCCA00
sudo echo "deb https://artifacts.loraserver.io/packages/2.x/deb stable main" | sudo tee /etc/apt/sources.list.d/loraserver.list
sudo apt-get update
```
Install LoRa Server
```
sudo apt-get install loraserver
```

Will Response
```

---------------------------------------------------------------------------------
A sample configuration file has been copied to: /etc/loraserver/loraserver.toml
After setting the correct values, run the following command to start loraserver:

$ sudo systemctl start loraserver
---------------------------------------------------------------------------------




Created symlink from /etc/systemd/system/multi-user.target.wants/loraserver.service to /lib/systemd/system/loraserver.service.
```
Change Postgres DSN 
```
dsn="postgres://loraserver_ns:loraserver_ns@localhost/loraserver_ns?sslmode=disable"
```
Change Network server band to:
```
 name="US_902_928"
```
Change time zone to:
```
America/Mexico_City
```


### Install LoRa App Server

```
sudo apt-get install lora-app-server
```
### Creating an user and database
```
sudo -u postgres psql
```
**Within the PostgreSQL prompt, enter the following queries:**
```
-- create the loraserver_as user
create role loraserver_as with login password 'dbpassword';

-- create the loraserver_as database
create database loraserver_as with owner loraserver_as;

-- enable the trigram extension
\c loraserver_as
create extension pg_trgm;

-- exit the prompt
\q
```

### To verify if the user and database have been setup correctly, try to connect to it:
```
psql -h localhost -U loraserver_as -W loraserver_as
```
### Edit config:
```
sudo vim /etc/lora-app-server/lora-app-server.toml
```
Change 
```
dsn="postgres://loraserver_ns:loraserver_ns@localhost/loraserver_ns?sslmode=disable"
 [application_server.external_api]
  jwt_secret="verysecret"
```

### Start Server:
```
sudo systemctl start lora-app-server
```