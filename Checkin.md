## Raspberry Pi mit RC-Car nutzen 

Diese Anleitung beschreibt, wie du dich als Tester auf dem Raspberry Pi anmeldest, dich bei Bedarf mit einem neuen WLAN verbindest und das RC-Car steuerst.

---
### 1. Mit neuem WLAN verbinden (falls nötig)

Befindet sich der Raspberrypi nicht an der DHBW, sollte die WLAN-Verbindung wie folgt eingerichtet werden:

    sudo raspi-config

1. Wähle `1 System Options`  
2. Dann `S1 Wireless LAN`  
3. Gib **SSID (WLAN-Name)** und **Passwort** ein  
4. Beende das Menü mit `<Finish>`  
5. Der Pi sollte sich automatisch verbinden  

Um die Verbindung zu prüfen:

    ping raspberrypi.local
---

### 2. Verbindung mit dem RaspberryPi über SSH aufbauen
Auf dem eigenen Rechner ein Terminal oder die Eingabeaufforderung öffnen und folgenden Befehl eingeben:

    ssh tester@raspberrypi.local
---

### 3. Als Tester anmelden

Beim Start des RaspberryPi eingeben:

Anmeldedaten:  
- **Benutzername:** tester  
- **Passwort:** 123456

---

### 4. Projekt starten (RC-Car steuern)

Das Repo auf den Raspi-User klonen:

    git clone git@github.com:Disturbtion273/rc-car-raspi.git

In das Repo navigieren:

    cd repos/rc-car-raspi/

Hole den neusten Stand vom Repository:

    git pull

Führe die Setup-Datei aus:

    ./setup.sh

Aktiviere das Python venv:

    source venv/bin/activate

Wechsle in den Projektordner:

    cd rc-car-raspi/

Starte das Steuerungs-Skript:

    ./run.sh

## RC-Car App

### Voraussetzungen

- .NET SDK 9
```
donet --version
```
- MAUI workload
```
dotnet workload install maui
```
- Android SDK (Android Studio oder Command Line)
- iOS Emulator (Xcode)

### Projekt starten

- Maui App Projekt clonen
```
git clone https://github.com/Disturbtion273/rc-car-maui-app.git
```
- Auf Rider Terminal:
```
dotnet restore
dotnet build
```
- Unter Run/Debug Configurations das richtige MAUI-Ziel auswählen:
- Entweder iOS oder Android Emulator einrichten und Run klicken