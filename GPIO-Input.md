# GPIO Pinnen
De Raspberry PI heeft verschillende 'General Purpose Input Output' ofwel GPIO pinnen die je kan gebruiken om zaken mee aan te sturen of om zaken mee uit te lezen.

Om een GPIO als input in te stellen moet je de volgende zaken op orde hebben:
* De pin moet output geschikt zijn
* De pin moet ingesteld worden als input

Vervolgens kan je de pin uitlezen en krijg je een 0 of 1 terug.

# Demo
Deze demo gebruikt de python module `RPi.GPIO` welke kan worden geinstalleerd met `sudo apt install python3-rpi.gpio`
```
import RPi.GPIO as GPIO
import time

schakelaar = 15

GPIO.setmode(GPIO.BOARD)
GPIO.setup(schakelaar, GPIO.IN)

print("Waiting until switch is pressed...")
while GPIO.input(schakelaar) == 0:
    time.sleep(0.1)

print("Switch is pressed!")
```