Welcome to the Raspberry_Pi_NAS_by_Perry wiki!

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




