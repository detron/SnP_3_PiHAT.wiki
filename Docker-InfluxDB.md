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