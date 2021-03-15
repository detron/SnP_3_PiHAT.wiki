# GPIO Pinnen
De Raspberry PI heeft verschillende 'General Purpose Input Output' ofwel GPIO pinnen die je kan gebruiken om zaken mee aan te sturen of om zaken mee uit te lezen.

De GPIO pinnen zijn individueel in/uit te schakelen door eenvoudig de waarde op 0 (uit) of 1 (aan) te zetten. Voor je dit kan doen moet je een aantal zaken in orde hebben:
* De pin moet output geschikt zijn
* De pin moet ingesteld worden als output

# Demo
Deze demo gebruikt de python module `RPi.GPIO` welke kan worden geinstalleerd met `sudo apt install python3-rpi.gpio`
```
import RPi.GPIO as GPIO
import time

led_groen = 35
led_geel = 36
led_rood = 38
led_blauw = 37

GPIO.setmode(GPIO.BOARD)
for i in [led_groen, led_geel, led_rood, led_blauw]:
    GPIO.setup(i, GPIO.OUT)

try:
    while (True):
        GPIO.output(led_blauw,0)
        GPIO.output(led_groen,1)
        time.sleep(1)
        GPIO.output(led_groen,0)
        GPIO.output(led_geel,1)
        time.sleep(1)
        GPIO.output(led_geel,0)
        GPIO.output(led_rood,1)
        time.sleep(1)
        GPIO.output(led_rood,0)
        GPIO.output(led_blauw,1)
        time.sleep(1)
except:
    GPIO.cleanup()
```