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
Voor we verbinding kunnen maken hebben we de influxDB client nodig:
```
sudo apt install influxdb-client
```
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

# Koppel de bende aan elkaar
In Grafana kan je inloggen met `admin` en `admin` maar dan moet je nog wel de influxdb als data-source toevoegen. De hostname is `influxdb` (de naam van de influxdb container in docker-compose) en de username en password staan ook in bovenstaande docker-compose

In de git repository staat een grafana-lokaal.py in de demo map. Deze is ingericht om direct waarden naar grafana te duwen.

Om het dashboard in Grafana te krijgen kan je er zelf 1 bouwen; of je neemt de volgende JSON om te importeren:
```
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": "-- Grafana --",
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "type": "dashboard"
      }
    ]
  },
  "editable": true,
  "gnetId": null,
  "graphTooltip": 0,
  "id": 1,
  "links": [],
  "panels": [
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 24,
        "x": 0,
        "y": 0
      },
      "hiddenSeries": false,
      "id": 6,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.3",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "groupBy": [
            {
              "params": [
                "$__interval"
              ],
              "type": "time"
            },
            {
              "params": [
                "locatie"
              ],
              "type": "tag"
            },
            {
              "params": [
                "none"
              ],
              "type": "fill"
            }
          ],
          "measurement": "environment",
          "orderByTime": "ASC",
          "policy": "default",
          "refId": "A",
          "resultFormat": "time_series",
          "select": [
            [
              {
                "params": [
                  "humidity"
                ],
                "type": "field"
              },
              {
                "params": [],
                "type": "mean"
              }
            ]
          ],
          "tags": []
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Luchtvochtigheid",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:409",
          "format": "percent",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:410",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 24,
        "x": 0,
        "y": 8
      },
      "hiddenSeries": false,
      "id": 4,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.3",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "groupBy": [
            {
              "params": [
                "$__interval"
              ],
              "type": "time"
            },
            {
              "params": [
                "naam"
              ],
              "type": "tag"
            },
            {
              "params": [
                "none"
              ],
              "type": "fill"
            }
          ],
          "measurement": "environment",
          "orderByTime": "ASC",
          "policy": "default",
          "refId": "A",
          "resultFormat": "time_series",
          "select": [
            [
              {
                "params": [
                  "temperature"
                ],
                "type": "field"
              },
              {
                "params": [],
                "type": "mean"
              }
            ]
          ],
          "tags": []
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Temperatuur",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:236",
          "format": "celsius",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:237",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 7,
        "w": 24,
        "x": 0,
        "y": 16
      },
      "hiddenSeries": false,
      "id": 2,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.3",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "alias": "",
          "groupBy": [
            {
              "params": [
                "$__interval"
              ],
              "type": "time"
            },
            {
              "params": [
                "locatie"
              ],
              "type": "tag"
            },
            {
              "params": [
                "none"
              ],
              "type": "fill"
            }
          ],
          "measurement": "environment",
          "orderByTime": "ASC",
          "policy": "one_week",
          "refId": "A",
          "resultFormat": "time_series",
          "select": [
            [
              {
                "params": [
                  "pressure"
                ],
                "type": "field"
              },
              {
                "params": [],
                "type": "mean"
              }
            ]
          ],
          "tags": []
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Pressure",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:78",
          "format": "pressurehpa",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:79",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    }
  ],
  "refresh": "1m",
  "schemaVersion": 27,
  "style": "dark",
  "tags": [],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-30m",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "",
  "title": "BME280",
  "uid": "nODoju8Mz",
  "version": 3
}
```
