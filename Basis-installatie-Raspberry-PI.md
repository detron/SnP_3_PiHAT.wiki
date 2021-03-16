# Micro SD kaart voorbereiden
De Raspberry PI zal standaard opstarten van een micro-sd kaart. Iedere kaart van 8GB of groter zou zeker moeten volstaan. Een trage kaart kan echter wel voor een vervelende ervaring zorgen; het loont dus om te kijken of je toevallig een snellere hebt die je hiervoor kan inzetten.

Ga allereerst naar https://www.raspberrypi.org/software/ om de imager te downloaden. Deze applicatie zal een micro-sd kaart voorbereiden om van te kunnen opstarten.

Na het installeren van de basis image zou je deze in je Raspberry PI kunnen steken. Lees echter nog even verder voor alternatieve opties die je op dit moment hebt.

![](https://github.com/detron/SnP_3_PiHAT/raw/master/images/2021-03-15%2019_28_56-Raspberry%20Pi%20Imager%20v1.5.png)

# Headless via WiFi en SSH
Indien je een toetsenbord, muis en display over hebt zou je de Raspberry PI prima volledig kunnen aansluiten om deze zo als "desktop" te gebruiken.

Ik vind het vaak prettig om de Raspberry PI headless te kunnen gebruiken, dus zonder display, toetsenbord en muis. Enkel de powerstekker erin en gaan.

Om dit voor elkaar te krijgen moet de micro-sd kaart worden aangepast voor je hiermee gaat opstarten. De Raspberry moet immers weten dat hij de SSH server moet starten en hij dient je wifi credentials te weten (tenzij je hem bedraad aansluit uiteraard)

## SSH
Om SSH vanaf de 1e boot in te schakelen kan je eenvoudig op de FAT32 partitie van je micro-sd kaart een leeg bestand maken met de naam `ssh`. Dit is voldoende om ervoor te zorgen dat SSH voortaan automatisch start.

Het kan zijn dat na het maken van de SD card je hem even opnieuw in je PC moet stoppen; daarna moet de FAT partitie zichtbaar en toegankelijk zijn.

## RJ45 / Ethernet
Indien je hem bedraad gaat aansluiten kan je de volgende paragraaf skippen en zou je Raspberry PI na opstarten direct bereikbaar moeten zijn via SSH. Echter als je WiFi wil gebruiken lees dan nog even verder.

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

Pas uiteraard de naam en de psk aan; let op, de naam van je Wifi netwerk is hoofdlettergevoelig!

# Connecting...
Als je bovenstaande hebt doorgewerkt prik je de micro-SD kaart in je Raspberry PI en sluit de voeding aan (plus eventueel rj45 als je niet voor wifi kiest).

Na enkele minuten zou de Raspberry Pi bereikbaar moeten zijn via raspberrypi.local:
```
C:\Users\Eric>ping raspberrypi.local

Pinging raspberrypi.local [fe80::6b79:610:1fc2:b0b6%30] with 32 bytes of data:
Reply from fe80::6b79:610:1fc2:b0b6%30: time=1ms
Reply from fe80::6b79:610:1fc2:b0b6%30: time=1ms
Reply from fe80::6b79:610:1fc2:b0b6%30: time=1ms
Reply from fe80::6b79:610:1fc2:b0b6%30: time=1ms

Ping statistics for fe80::6b79:610:1fc2:b0b6%30:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 1ms, Average = 1ms
```

**LET OP** Helaas is de WiFi adapter van je PI 'by default' niet handig ingesteld. Door power-saving kan het voorkomen dat hij zich niet laat pingen en dus ook niet op mDNS reageert. Als je in je router opzoekt welk IPv4 adres hij heeft gekregen en je blijft dit adres wat langer pingen zal je zien dat hij na een tijdje wel gaat reageren:

```
C:\Users\Eric>ping 10.4.10.60

Pinging 10.4.10.60 with 32 bytes of data:
Reply from 10.4.10.55: Destination host unreachable.
Reply from 10.4.10.55: Destination host unreachable.
Reply from 10.4.10.55: Destination host unreachable.
Reply from 10.4.10.60: bytes=32 time=3ms TTL=64

Ping statistics for 10.4.10.60:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 3ms, Maximum = 3ms, Average = 3ms
```

Daarom is het aan te raden deze power-saving uit te zetten via SSH zodra je kan inloggen. Met bijvoorbeeld Putty log je in op de Raspberry PI en gaat vervolgens het volgende commando uitvoeren: `sudo iw wlan0 set power_save off`

De standaard inloggegevens zijn: 

username: pi
wachtwoord: raspberry

Om deze wijziging permanent te maken na iedere reboot kunnen we het bestand `/etc/rc.local` aanpassen door deze regel op te nemen voor de `exit 0`.
Open het bestand met een editor: `sudo nano /etc/rc.local` en zorg ervoor dat de inhoud er als volgt uitziet:

```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
  printf "My IP address is %s\n" "$_IP"
fi

iw wlan0 set power_save off

exit 0
```

Vervolgens sluit je af met CTRL-X en druk je op Y gevolgd door [enter]

Als we de PI nu herstarten en de power_save controleren zullen we zien dat deze uit staat:
```
pi@raspberrypi:~ $ sudo iw wlan0 get power_save
Power save: off
```