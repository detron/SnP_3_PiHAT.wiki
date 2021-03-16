# Intro
Om alle sensoren van alle deelnemers een beetje leuk in beeld te krijgen heb ik een grafana server opgezet met een InfluxDB backend.

https://grafana.cloud.frotmail.nl (user: guest pass: snp#3)

# Installatie
`sudo apt install influxdb-client python3-influxdb` Is voldoende om de software voor influx op de PI te krijgen. Je installeert zo de client-side package en de python3 module.

Als je ook de server kant wil hosten op je Raspberry PI komt (hier)[Docker%20InfluxDB] nog een pagina over die inrichting :)

# CLI Test
Maak verbinding met:
```
influx -host influx.cloud.frotmail.nl -ssl
```

en log vervolgens in met de user snp3 (wachtwoord zal ik delen):
```
influx -host influx.cloud.frotmail.nl -ssl 
Connected to https://influx.cloud.frotmail.nl:8086 version 1.8.4
InfluxDB shell version: 1.6.4
> auth
username: snp3
password: 
> show databases
name: databases
name
----
grafana
>
```

Je ziet hier dat je met show databases de database van grafana ziet. De snp3 user heeft schrijfrechten en hiermee kan je je metingen wegschrijven in de database.

# Demo code

```
import bme280pi
from influxdb import InfluxDBClient

locatie = "too_lame_to_change_location"
naam = "nobody"

try:
    print("Retrieving sensor data...")
    sensor = bme280pi.Sensor()
    sensordata = sensor.get_data()
    humidity = sensordata['humidity']
    temperature = sensordata['temperature']
    pressure = sensordata['pressure']
except:
    raise Exception('Error retrieving sensor data')

print("Sensor data retrieved... Writing to db...")

try:
    db = InfluxDBClient('influx.cloud.frotmail.nl',8086,'snp3','ohsosecret','grafana', ssl=True)
    jso = [ {"measurement": "environment", "tags":{"locatie": locatie, "naam": naam }, "fields": { "temperature": temperature, "humidity": humidity, "pressure": pressure } }]
    db.write_points(jso)
except Exception as e:
    print("Dit is een foutmelding:",e)

```