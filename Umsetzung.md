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
- die Spannung des ESP reicht anscheinend nicht aus, um den ESC zuverlässig anzusteuern. Wir haben mehrere
3.3V auf 5V Pegelkonverter bestellt

#### 10.03.2026

- Tests mit Propellern

#### 12.03.2026

- neue Propeller gedruckt; jetzt haben wir alle
- die Pegelkonverter sind angekommen; damit konnten wir 3/4 Motoren zuverlässig ansteuern. Allerdings
ist der ESC wieder kaputtgegangen; deshalb haben wir einen neuen bestellt.

#### 17.03.2026

-?

#### 18.03.2026

-? Abgabe

# Erklärung des Programms
## Datenformat

Jedes Paket besteht aus Befehl und Payload:

Die ersten 8 Bit sind der Befehl, wobei die einzelnen Befehle per enum als Konstanten definiert sind.

Die Payload hängt vom Befehl ab. Einige Befehle (z.B. `OptionSelectBtC`) benötigen keine weiteren Daten,
weshalb diese Pakete 1 Byte lang sind.

Andere Befehle, wie `DebugEnableLogging`, haben ein einziges Payload-Byte, welches das Logging über die
Serielle Schnittstelle kontrolliert.

`DebugSetThrottle` hat 4 Byte, die jeweils die gewünschte Auslastung eines einzelnen Motors definieren.

Die Payload von `SetMotionVectors` ist 6 Bytes lang und besteht aus 3 Vektoren: Richtung und Drehung.

## ESP32

Der ESP32 muss einige wichtige Sachen machen: die BLE-Characteristic definieren, den Advertising-Modus
starten und einen UDP-Server starten. Damit die Drohne eine feste IP hat, öffnet der ESP auch sein eigenes
WLAN.

Die Ansteuerung der Motoren erfolgt über LEDC, da der ESP32-S3 die Standard-Arduinofunktionen wie
`analogWrite` nicht unterstützt. LEDC generiert PWM-Signale und wird so konfiguriert, dass es mit einer
Frequenz von 50 Hz arbeitet. Der ESC erwartet 1 - 2 ms lange Impulse, wobei 1 ms 0% Auslastung und 2 ms
100% Auslastung des entsprechenden Motors bedeuten.

## Fernbedienung

Die Logik der Fernbedienung beinhaltet zwei Wichtige Klassen: `randomly::Backend` und `randomly::Drone`.
Da alle Klassen sich im Namespace randomly befinden, lasse ich diesen ab jetzt weg.

### class Backend
Das Backend verwaltet mehrere relevante Daten, zum Beispiel den Programmzustand (Debugmodus) und die
aktuelle Kommunikationsmethode. Außerdem werden hier Platformabhängige Flags gesetzt
(z.B. `Qt::FramelessWindowHint`, um unter Android die Statusleiste auszublenden).

### class Drone
Drone ist eine abstrakte Klasse, die das Basismodell für alle Kommunikationswege bildet. Zum Beispiel
werden wichtige Funktionen wie `public virtual void Drone::start()` und `public virtual void Drone::stop()`
definiert, die bei Kommunikationswechseln aufgerufen werden. Sie sind dafür zuständig, Ressourcen freizugeben
und die Kommunikation ordentlich zu starten.

Außerdem wird `public virtual void Drone::sendCommands()` deklariert. Diese Funktion soll, wie der Name
sagt, Befehle an die Drohne senden.

Dafür steht eine Interne API zur Verfügung. Diese besteht bis jetzt nur aus `protected QByteArray Drone::preparePayload()`,
welche den Befehl vorbereitet und in ein von Qt-Klassen benutzbares Format (ein `QByteArray`) bringt. Dafür benutzen wir
einen `QDataStream`, der dafür sorgt, dass die Byteorder stimmt. Außerdem kann man mit einem `QDataStream`
z.B. 8-Bit-Integer in ein einzelnes Byte schreiben.

### class UdpDrone, class BtLEDrone, class BtDrone

Diese Klassen sind von `Drone` abgeleitet und implementieren `start()`, `stop()` und `sendCommands()`
für ihr jeweiliges Protokoll.

# Reflexion der Arbeit

Wir haben viel zu wenig eingeplant, dass Hardware kaputt geht. Alleine dadurch, dass 2 ESCs durchgebrannt
sind, haben wir 3 Wochen verloren.

Wir hätten vielleicht auch mehr Dokumentationen lesen sollen; dann wäre uns vielleicht auch früher
aufgefallen, dass wir einen Pegelkonverter als Schnittstelle zwischen ESC und ESP brauchen.

# Offene Arbeiten
- LiPo aufladen
- Rotoren drucken
- neuer ESC


# Messwerte

bei 18V

Basislast: 0.055 A

Ein Motor auf 100%: 1.25 A

alle bei 50%: 2.675 A
