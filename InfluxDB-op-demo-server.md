# Intro
Om alle sensoren van alle deelnemers een beetje leuk in beeld te krijgen heb ik een grafana server opgezet met een InfluxDB backend.

https://grafana.cloud.frotmail.nl (user: guest pass: snp#3)

# Installatie
`sudo apt install influxdb-client python3-influxdb` Is voldoende om de software voor influx op de PI te krijgen. Je installeert zo de client-side package en de python3 module.

# CLI Test
Maak verbinding met:
```
influx -host influx.cloud.frotmail.nl -ssl
```

en log vervolgens in:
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