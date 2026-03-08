Bis jetzt versuchen wir nur den Code aus dem letzten Jahr zum laufen zu bringen
Wir warten auch auf Teile, wie z.B. einen LiPo-Akku

# Chronik der Entwicklung

#### 06.01.2026
- Code des letzten Jahres ausprobiert; hat nicht funktioniert. Die Drohne wollte nicht starten
- ESP rausgesucht & bestellt

#### 08.01.2026
- kleinere Propeller gedruckt; immer noch zu groß
- grobe Projektstruktur; Github-Repo aufgeräumt
- Die Drohne hat ca. 3 mal Geräusche gemacht, und ist dann nach ca. sofort wieder ausgegangen
- Wir hassen Windows/CMD/Powershell mehr als zuvor
- Dokumentation angefangen/Strukturiert

#### 13.01.2026
- Docs in ein Github Wiki refactored

#### 15.01.2026
- an den Docs weitergearbeitet

#### 20.01.2026
- Planung vorläufig fertiggestellt
- ESP-Programmierumgebung installiert (https://github.com/espressif/esp-idf.git)
- Hello world! ausgeführt (examples/hello_world in obigem Repo)
- Blinky ausgeführt (examples/blink in obigem Repo)

#### 22.01.2026
- abgerissenes Kabel wieder angelötet
- den ESP32 in Arduino zum laufen gebracht
- https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html#wi-fi-ap-example ausgeführt

- 3d Modell für drohne gefunden und testdruck gestartet
- 3d drucker war kaputt, ich musste reparieren :(

#### 27.01.2026
- neues Gehäuse rausgesucht
- Logik für die Fernbedienung implementiert

#### 29.01.2026
- Gehäuse/Propeller gedruckt
- Network-stack des ESP implementiert

#### 10.02.2026
- UDP statt TCP für Verbindung genutzt

#### 12.02.2026
- erstes mal per Fernbedienung angesteuert; ESC funktionierte nicht

#### 17.02.2026
- weiter mit dem ESC experimentiert
- temporäre Stromversorgung da LiPo fehlte

#### 19.02.2026
- einige Logikfehler korrigiert (falsche Konstanten etc.)
- große Debugging-Session mit Oszilloskop und Multimeter
- ESC ist durchgebrannt
- neuer ESC bestellt

#### 24.02.2026
- versucht, eine Bluetooth-Verbindung (nicht BtLE) herzustellen; Qt weigerte sich

#### 26.02.2026
- der neue ESC ist angekommen
- Motoren angelötet & erfolgreich angesteuert
- Fernbedienung weiterprogrammiert: Debugmodus (Kontrolle über einzelne Motoren)
und "normaler" Modus: Richtung und Höhenändernung in Form von Joystick und Slider

#### 03.03.2026
- alle Motoren außer Motor 4 lassen sich nicht mehr ansteuern

#### 05.03.2026
- die Spannung des ESP reicht anscheinend nicht aus, um den ESC zuverlässig anzusteuern. Wir haben
3.3V auf 5V Verstärker bestellt

#### 10.03.2026

-?

#### 12.03.2026

-?

#### 16.03.2026

-?

#### 18.03.2026

-? Abgabe

# Erklärung des Programms
## Datenformat

BTLE: 1 Service
2 Characteristics:
- r (commands)
- w (debug info)

format in r: 

- 8 bit command (debug? 0 0 0 0 0 0 0)

- jeweils 8 bit dx, dy, dz. dz ist dHöhe + 

- 8 bit rz

falls debug gesetzt ist:
- jeweils 16 bit Motorleistung für jeden Motor


## Fernbedienung
### Drone::preparePayload

Ein QByteArray ist mehr oder weniger ein sicherer Buffer, der von Qt für verschiedene IO-Operationen 
benutzt wird (z.B. Daten in einen Socket schreiben). Diese funktion formatiert mithilfe eines QDataStreams
die Daten etc ich habe keine Zeit mehr // TODO:

# Reflexion der Arbeit
# Offene Arbeiten
- LiPo aufladen
- Rotoren drucken
- Fernbedienung schreiben
