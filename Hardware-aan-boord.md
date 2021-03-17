# LED's
Er zitten 4 SMD ledjes op het bord, aansturen van deze ledjes kan met de GPIO pinnen 35 t/m 38. Voor meer informatie zie ook [GPIO Output](GPIO%20Output)

# Schakelaar
1 schakelaar aanwezig. Bijvoorbeeld in te zetten als 'shutdown' knop?? Zie [GPIO Input](GPIO%20Input)

# BME280 Sensor
Op een JST kabel zodat je hem zeker niet frituurt: de [BME280](BME280%20Sensor) sensor met luchtvochtigheid, temperatuur en luchtdruk meting!

# Shitty Addon
In de wereld van Hacking events zijn de zogenaamde "event badges" een wereld op zichzelf. Voor ieder zich respecterend event wordt er een badge ontwikkeld. Maar een event badge is geen echte event badge zonder een "shitty addon" header. Daarmee kan je allerlei "randapparatuur" op de badge aansluiten...

Hieronder de originele beschrijving van deze "standaard"!
![](https://github.com/detron/SnP_3_PiHAT/raw/master/images/standard1.png)

Voor meer informatie zie ook de beschrijving op Hackaday: https://hackaday.com/2019/03/20/introducing-the-shitty-add-on-v1-69bis-standard/

# OLED
Helaas is deze optie gesneuveld door slechte leverbaarheid. Op eigen initiatief toevoegen is zeker mogelijk!
De OLED die ik had besteld was een SH1106 module. Deze lijkt erg veel op de SSD1306 maar let op; de VCC en GND zijn hiervan omgedraait!

Mocht je dus de OLED module alsnog willen bestellen let dan op de pinout:
* pin 1: GND
* pin 2: VCC
* pin 3: SCL
* pin 4: SDA

Er zijn SPI versies van de OLED module; deze hebben meer pinnen en dat gaat dus ook niet zomaar passen :) 
Je hebt dus de I2C versie nodig!

# MosFET
Om zelf solderen toch nog een beetje aan te moedigen hebben we wat extra componenten bijgeleverd. Het is hiermee mogelijk een MOSFET toe te voegen aan het bordje om zo bijvoorbeeld een 5V output te schakelen met meer vermogen.

![](https://github.com/detron/SnP_3_PiHAT/raw/master/images/mosfet_schema.png)

De meegeleverde MOSFET is een zogenaamde N-channel MOSFET. Dit betekend dat het te schakelen apparaat permanent aan de +5v hangt maar dat de GND of - wordt geschakeld door de MOSFET.

Allereerst dien je een GPIO pin te kiezen waar je de MOSFET mee gaat schakelen.
GPIO 0 en 1 zijn 'speciaal' en kan je niet zomaar gebruiken, pak bijvoorbeeld GPIO17 of GPIO18...

Vervolgens kan je in de datasheet van de MOSTFET opzoeken welke pinnen waar voor gebruikt moeten worden: https://datasheetspdf.com/pdf-file/729030/Alpha&OmegaSemiconductors/AOD482/1

![](https://github.com/detron/SnP_3_PiHAT/raw/master/images/mosfet-pins.png)
* Gate: Pin 1 - Dit is de pin die naar je Raspberry PI GPIO gaat via een weerstand
* Drain: Pin 2 - Dit is een korte pin; de brede connector aan de bovenzijde is ook de drain. Dit wordt aangesloten op de - van het te schakelen apparaat
* Source: Pin 3 - Deze gaat naar de GND van je Raspberry PI.

Daarna kan je zelf de soldeerbout ter hand nemen en bakken maar :P

Het raster van soldeerpads bevat nog 1 eigenschap die je moet weten, de onderste en bovenste rij pads zijn met elkaar verbonden en bieden GND en 5V+ aan. Zie daarvoor ook het opschrift op je PCB
