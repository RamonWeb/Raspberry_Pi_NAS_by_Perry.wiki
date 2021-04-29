Welcome to the Raspberry_Pi_NAS_by_Perry wiki!

alle Daten für das Gehäuse/Case sind bei https://www.thingiverse.com/thing:4841380
und auch hier...
![und es ist geschaft](https://github.com/RamonWeb/Raspberry_Pi_NAS_by_Perry/blob/main/photo_2021-04-27_12-46-25.jpg)


Alle STL Datein per Slicer an deinen Drucker anpassen...

**Ecke1_4x.stl** : sind die Eckleisten des Gehäuses die 4 x gedruckt werden, an den Bohrungen habe ich von innen M3 Muttern eingeklebt. Um die Ecken mit der Front und Rückwand zu verschrauben.

**Basis_Raspi_Netzteil.stl** : wird das Netztei,Raspi und LM2596S DC-DC aufgeschraubt und verkabelt...

**HDD-Träger.stl** : sind bei mir eine 2,5 Zoll und eine 3,5 Zoll Festplatten eingebaut. (bei 3,5Zoll HDD brauch man die 12V für den USB Festplatten-Adapter)


**profil_HDD-Träger_2x.stl** : 2x Drucken
**profil_Raspi_Netzteil_2x.stl** : 2x Drucken ... Da werden die Basis und HDD-Träger eingeschoben...

Zusammenbau... als Wände sind Laminatreste verwendet. Einfach zuschneiden so etwa 2x 210mmx165mm und 2x 210mmx110mm.


.... 



Installiert ein Raspbian - Image auf eine SD Karte

z.B. mit https://www.balena.io/etcher/ und https://www.raspberrypi.org/downloads/

Startet nun den Raspberry Pi neu, damit die gemachten Änderungen übernommen werden.

Update / Upgrade

Schließlich ist das System noch auf den aktuellen Stand zu bringen.

Stellt wieder die SSH-Verbindung zum Raspberry Pi:

ssh pi@raspberrypi.local

Verwendet für die Aktualisierung des Systems die integrierte Paketverwaltung. Mit den folgenden Befehlen wird dies erledigt:

`sudo apt-get update && sudo apt-get upgrade -y` 

`sudo reboot`



Software Installation ..OMV

`wget -O – https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install | sudo bash`

und wieder Neustarten... da ist alles bereit... 

Die ganze Konfiguration kann jetzt über einen Webbrowser in euren lokalen Netz gemacht werden...




