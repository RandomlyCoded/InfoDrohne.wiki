*freestyling since 2026*

# Hardware

Die Schaltung besteht hauptsächlich aus zwei Platinen: dem ESC und dem ESP.
Der ESP ist für die Verbindung und Kontrolle der Drohne zuständig, wofür er PWM-Signale an den ESC 
schickt. Der ESC fungiert als Motortreiber, er wandelt also die PWM-Signale des ESP in 3-Phasen-Strom
für die Motoren um und verstärkt die Spannung. Der ESC ist auch die Schnittstelle zwischen dem LiPo-Akku
und der Schaltung. Da er aber an den Ausgangpins für den Controller die gleiche Spannung wie an der
Batterie abgibt (12-16V), müssen wir noch einen Buck Converter dazwischenschalten, der diese hohe
Spannung auf ein ESP-verträgliches Niveau (5V) absenkt.

Am Ende sollen alle Verbindungen festgelötet werden, um das Breadboard an Gewicht einzusparen und
die Verbindungssicherheit zu erhöhen.

# Software

Auf dem ESP soll ein Programm laufen, das eine Bluetooth-Low-Energy-Characteristic bereitstellt. Über
diese werden Steuerbefehle gesendet.

Als Backup soll ein UDP-Server laufen, der die gleichen Befehle annimmt.


Die Fernbedienung soll ein einfaches Programm sein, das eine Bluetooth-Low-Energy-Verbindung mit dem
ESP aufnimmt und Steuerbefehle sendet.

# Zeitplanung

## Do 22.1.

- ESP-32 ausprobieren (Blinky etc.)
- erste WiFiversuche ("Hello World"/"Ping-Pong" hin- und herschicken)
- LiPo/Bleiakku-Ladung sicherstellen (Ladegerät)

## Di 27.1.
- Funktionalität der Fernsteuerung implementieren

## Do 29.1.
- Funktionalität der Fernsteuerung implementieren

## Di 3.2.
- Steuerung auf dem ESP implementieren

## Do 5.2.
- Steuerung auf dem ESP implementieren

## Di 10.2.
- Steuerung auf dem ESP implementieren

## Do 12.2.
- Steuerung auf dem ESP implementieren

## Di 17.2.
- Propeller, neues Gehäuse drucken & testen

## Do 19.2.
- Propeller, neues Gehäuse drucken & testen

## Di 24.2.
- versuchen, die Drohne schweben zu lassen (Akku auf dem Tisch)

## Do 26.2.
- versuchen, die Drohne schweben zu lassen & zu kontrollieren (Akku auf dem Tisch)

## Di 3.3.
- Voller Aufbau der Drohne

## Do 5.3.
    [] Puffer

## Di 10.3.
    [] Puffer 

## Do 12.3.
    [] Puffer

## Fr 13.3.
- Projektabgabe *hoffentlich funktionierts*

# Herausforderungen

