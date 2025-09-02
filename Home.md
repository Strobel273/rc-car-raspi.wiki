# Features
* Auto steuern über App -> UI (Geschwindigkeit, Steuerknöpfe), Kamera Anzeige zum steuern, 
* Selbstfahrmöglichkeit des Autos 
* Erkennung von Zeichen über einfach KI 
* Auto steuern über Sprache 
* evtl. Steuerung vom Auto über Kontroller 
* Verbindung mit Wlan

# Architektur
* RasPi Code in C#
* evtl. RasPi Libraries
* App/Ui Design in .net Maui
* Rc-Car mit Sensoren, Kamera, Lautsprecher, Motor/Lenkung 
* JSON Format für Kommunikation von App -> Car:
> `{"speed": "<-100 - 100>", "steering": "<0 - 100>", "pan": "<-1 | 0 | 1>", "tilt": "<-1 | 0 | 1>", "panSpeed": <0 - 100>, "tiltSpeed": <0 - 100>}` <br><br>
> One time on mode selection: `{"drivingMode": "manual" | "semiautomatic" | "automatic"}`

pan -> camera horizontal <br>
tilt -> camera vertical

* JSON Format für Kommunikation von Car-> App:
> `{"battery": "<0-100>", "label": <"stopp" | "achtung" | "sackgasse" | "unbegrenzt" | "kreuzung" | "abbiegen" | "durchfahrt_verboten" | "dreissig" | "fuenfzig">}`

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/8635b4ca-41d2-49d8-863a-0e8b62140e37" />

# Teambesprechungen
* Dailies alle 2-3 Tage in den Pause zwischen/nach Vorlesungen
* Weitere Besprechungen von daheim über Discord
* Sprintplaning vor der Sprintabgabe 

# UI-Design
[Figma](https://www.figma.com/design/DzFFayBa6wYZt8ozsoJbrR/RC-Car-App?node-id=0-1&p=f&t=ooekz9xtCyAKE7Nv-0)
