# Docker installatie
Voor het gemakt gaan we niet alleen Docker installeren, maar ook docker-compose waarmee we vrij eenvoudig een stack kunnen maken vanuit een yaml file:
```
sudo apt install docker-compose docker.io
```

Normaal heeft de `pi` user geen rechten om Docker te bedienen. Door de user `pi` aan de groep van docker toe te voegen kan je dit wel (na opnieuw inloggen)
```
sudo usermod -a -G docker pi
logout
```

Na opnieuw in te loggen kan je dan zien dat docker draait en nog geen containers heeft:
```
pi@raspberrypi:~ $ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

Ik heb ervoor gekozen de 'persistent' files te droppen in een mapje onder /opt:
```
sudo mkdir /opt/docker
```

# InfluxDB Container
hier staat een 1e versie van de docker-compose.yml waarin enkel de influxdb container staat:
```
version: '3.0'

networks:
  influx:
    driver: bridge
    
services:
  influxdb:
    container_name: influxdb
    image: influxdb:1.8
    volumes:
      - /opt/docker/stack_influx/data:/var/lib/influxdb
    restart: always
    networks:
    - influx
    environment:
    - INFLUXDB_HTTP_AUTH_ENABLED=true
    - INFLUXDB_ADMIN_USER=myadminuser
    - INFLUXDB_ADMIN_PASSWORD=veryverysecret
    ports:
    - 8086:8086
```
Deze file sla ik op in `/opt/docker/stack_influx/docker-compose.yml en vervoglens maak ik de container:
```
docker-compose up -d influxdb
```

Nu zal hij de image binnen trekken en de container aanmaken...
# Database aanmaken voor Grafana
Om een database te hebben waar we de metrics in weg kunnen schrijven (en Grafana mooie grafiekjes van kunnen laten maken) maken we deze eerst aan:
```
pi@raspberrypi:~ $ influx -host 127.0.0.1
Connected to http://127.0.0.1:8086 version 1.8.4
InfluxDB shell version: 1.6.4
> auth
username: adminuser
password: 
> create database grafana
> exit
```

Nu kunnen we verder met Grafana :)

# Grafana
Omdat grafana ook prima draait in een Docker container vullen we de docker-compose file nog wat aan:
```
version: '3.0'

networks:
  influx:
    driver: bridge
    
services:
  influxdb:
    container_name: influxdb
    image: influxdb:1.8
    volumes:
      - /opt/docker/stack_influx/data:/var/lib/influxdb
    restart: always
    networks:
    - influx
    environment:
    - INFLUXDB_HTTP_AUTH_ENABLED=true
    - INFLUXDB_ADMIN_USER=myadminuser
    - INFLUXDB_ADMIN_PASSWORD=veryverysecret
    ports:
    - 8086:8086
  grafana:
    container_name: grafana
    image: grafana/grafana
    environment:
      - TZ=Europe/Amsterdam
    volumes:
      - /opt/docker/stack_influx/grafana/data/var:/var/lib/grafana
    restart: always
    networks:
    - influx
    ports:
    - 3000:3000
```

Nu kunnen we bijna de grafana container starten... Om de een of andere reden wil grafana dat de rechten voor zijn volume goed staan:
```
sudo mkdir -p /opt/docker/stack_influx/grafana/data
sudo chown 472 /opt/docker/stack_influx/grafana/data -R
docker-compose up -d grafana
```

Nu zou Grafana moeten draaien op poort 3000
