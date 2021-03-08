# OS
Ik ga er vanuit dat je een recente versie van Raspberry PI OS draait: [hier te vinden](https://www.raspberrypi.org/software/) waarbij we nog wat aanvullende zaken gaan installeren.

Mogelijk dat deze instructies ook toepasbaar zijn op een andere, debian gebaseerde, distributie zoals Ubuntu. Dit is echter niet getest.

Heb je al een werkende Raspberry PI met een basis installatie + internet toegang? Lees dan verder bij de volgende paragraaf. Is je Raspberry PI nog "OS-loos" of wil je met een schone image beginnen ga dan eerst naar de:
* [Basis installatie Raspberry PI](Basis-installatie-Raspberry-PI)

# Prepare.sh
De voorbereidingen kan je op 2 manieren voor elkaar krijgen; als enkel commando die een script af trapt of als een serie commando's. De one-liner is als volgt:
`wget -O - https://github.com/detron/SnP_3_PiHAT/raw/master/prepare.sh | sudo sh -`
Wil je weten wat hier uiteindelijk gebeurt en/of voer je de stappen liever handmatig uit lees dan verder :)

# Packages
Tijdens de workshop zullen we voornamelijk python3 gebruiken en om de juiste packages hiervoor te installeren gaan we eerst APT bijwerken:
`sudo apt update`
Om vervolgens de volgende packages te installeren:
`sudo apt install python3-pip pigpio python3-smbus i2c-tools`

* python3-pip zorgt ervoor dat we eenvoudig aanvullende python modules kunnen laden
* pigpio is een package die meer opties voor de GPIO pinnen beschikbaar stelt (bijvoorbeeld hardware PWM)
* python3-smbus zorgt ervoor dat de we de hardware i2c bus eenvoudig kunnen gebruiken
* i2c-tools geeft ons de applicatie i2cdetect waarmee eenvoudig is te zien welke i2c apparaten herkend worden