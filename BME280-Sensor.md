# BME280
De BME280 sensor is te vinden aan het uiteinde van de "JST" kabel die in het pakketje te vinden is. De kabel kent 4 aders:
* VIN (5 volt in)
* GND (Ground / min)
* SCL (I2C Clock)
* SDA (I2C Data)

Wanneer je de kabel 180 graden gedraait zou aansluiten sloop je mogelijk de sensor. Daarom is er een socket gebruikt die vrij duidelijk aangeeft hoe hij er **wel** in moet :)

# Wat kan ik meten?
De BME280 sensor is dus een I2C apparaat dat je eenvoudig kan uitlezen met bijvoorbeeld Python. De sensor kan 3 verschillende zaken meten:
* Luchtdruk in hectopascal (hPa)
* Temperatuur in graden Celsius
* Relatieve luchtvochtigheid in procenten

# Demo
De python module bme280pi is vereist en eventueel te installeren met:
`pip3 install bme280pi`

```
import bme280pi

try:
    print("Retrieving sensor data...")
    sensor = bme280pi.Sensor()
    sensordata = sensor.get_data()
    print(sensordata)
except:
    raise Exception('Error retrieving sensor data')
```