# Micro SD kaart voorbereiden
De Raspberry PI zal standaard opstarten van een micro-sd kaart. Iedere kaart van 8GB of groter zou zeker moeten volstaan. Een trage kaart kan echter wel voor een vervelende ervaring zorgen; het loont dus om te kijken of je toevallig een snellere hebt die je hiervoor kan inzetten.

Ga allereerst naar https://www.raspberrypi.org/software/ om de imager te downloaden. Deze applicatie zal een micro-sd kaart voorbereiden om van te kunnen opstarten.

Na het installeren van de basis image zou je deze in je Raspberry PI kunnen steken. Lees echter nog even verder voor alternatieve opties die je op dit moment hebt.

![](https://github.com/detron/SnP_3_PiHAT/raw/master/2021-03-15%2019_28_56-Raspberry%20Pi%20Imager%20v1.5.png)

# Headless via WiFi en SSH
Indien je een toetsenbord, muis en display over hebt zou je de Raspberry PI prima volledig kunnen aansluiten om deze zo als "desktop" te gebruiken.

Ik vind het vaak prettig om de Raspberry PI headless te kunnen gebruiken, dus zonder display, toetsenbord en muis. Enkel de powerstekker erin en gaan.

Om dit voor elkaar te krijgen moet de micro-sd kaart worden aangepast voor je hiermee gaat opstarten. De Raspberry moet immers weten dat hij de SSH server moet starten en hij dient je wifi credentials te weten (tenzij je hem bedraad aansluit uiteraard)

## SSH
Om SSH vanaf de 1e boot in te schakelen kan je eenvoudig op de FAT32 partitie van je micro-sd kaart een leeg bestand maken met de naam `ssh`. Dit is voldoende om ervoor te zorgen dat SSH voortaan automatisch start.

## RJ45 / Ethernet
Indien je hem bedraad gaat aansluiten kan je hier stoppen en zou je Raspberry PI na opstarten direct bereikbaar moeten zijn via SSH. Echter als je WiFi wil gebruiken lees dan nog even verder.

## WiFi
Om vanaf de 1e boot verbinding te kunnen maken met je wireless netwerk thuis zal je de naam en het wachtwoord van je netwerk moeten opslaan op de MicroSD kaart. Hiervoor dien je met bijvoorbeeld notepad++ een tekst bestand aan te maken op de FAT32 partitie van de MicroSD kaart. Ik schrijf bewust notepad++ omdat de regeleindes van dit bestand voorzien moeten zijn van UNIX-style 'newlines' (\n) in plaats van de Windows methode (\r\n)

Het bestand heeft de naam `wpa_supplicant.conf` en de inhoud is als volgt:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=NL

network={
  ssid="MijnWifiNetwerk"
  psk="OhSoSecret"
  key_mgmt=WPA-PSK
}
```

Pas uiteraard de naam en de psk aan