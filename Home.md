# Intro
Welkom op de wiki voor de SnP workshop van 2021 :)

In een jaar van thuiswerken is het organiseren van een soldeer workshop wellicht niet het meest voor de hand liggend. "Als ik dan gewoon al het essentiële soldeerwerk doe, kan de rest kijken of ze nog wat willen toevoegen" klonk als een prima idee maar voor de goede orde: 

De volgende keer mogen jullie weer lekker zelf solderen! ;)

Jaap en ik hebben in de voorbereidingen getracht een eenvoudige addon te maken voor de Raspberry PI waar we een aantal zaken mee kunnen doen:
* Uitlezen van sensoren ([bme280](BME280%20Sensor))
* Aansturen van [LEDjes](GPIO%20Output) via GPIO pinnen
* Uitlezen van een eenvoudige [schakelaar](GPIO%20Input) via GPIO pin
* Aansluiten van zogenaamde "[shitty addons](shitty_addon)" :) (i2c bus in een "standaard" formfactor)
* Ruimte voor eigen invulling middels een raster van soldeerpads

We hadden eigenlijk ook een OLED display bedacht maar die bleken niet op tijd leverbaar dus deze is helaas komen te vervallen. Mocht je hem alsnog graag toevoegen dan kan je op bijvoorbeeld Aliexpress zoeken naar een SH1106 display op I2C (let op: geen SPI! En de pinout van een SSD1306 lijkt er veel op, maar de plus en min zijn omgedraaid!)

# Workshop
19 Maart zal er via Teams een workshop plaatsvinden waarin ik met jullie door de mogelijkheden wil lopen; wat zaken wil toelichten en interactief wat zaken wil bouwen met jullie.

Voor deelname aan de workshop is het handig om de Raspberry PI voor te bereiden met de verschillende tools en configuratie:
* [Configuratie Raspberry PI](Configuratie-Raspberry-PI)

# Het bordje
Je HAT komt deze week ongeveer binnen en bevat een printplaatje die er ongeveer als volgt uitziet:
![](https://github.com/detron/SnP_3_PiHAT/raw/master/images/PCB_v1.0_front.png)

Voor meer informatie over de mogelijkheden zie ook [deze pagina](Hardware%20aan%20boord)