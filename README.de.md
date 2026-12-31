# ESP32-Drehbank-DRO – Positionsanzeige für bis zu 4 Achsen

[English](README.md) | **Deutsch**

Eine digitale Positionsanzeige (DRO) für die Drehbank mit einem **ESP32 DevKit V1**. Sie liest bis zu
vier Maßstäbe (Glasmaßstäbe oder Magnetband) und zeigt die Positionen auf **jedem touchfähigen
Gerät** – Handy oder Tablet – als Webseite an, die der ESP32 über sein eigenes WLAN bereitstellt.
Keine App, kein Internet, kein eigenes Display nötig.

![Fertige DRO im Gehäuse an der Drehbank](images/dro_case_closed.jpg)

🎥 **Video:** [https://www.youtube.com/watch?v=9dQxbsSbBd4](https://www.youtube.com/watch?v=9dQxbsSbBd4)

🛠️ **Gehäusebau und Druck:** [https://www.youtube.com/watch?v=JSoUT4cyio0](https://www.youtube.com/watch?v=JSoUT4cyio0)

📺 Kanal: [Anton CNC auf YouTube](https://www.youtube.com/@boessi)

Firmware-Version: **v1.0**

---

## Inhalt

- [Funktionen](#funktionen)
- [Was liegt in diesem Repository](#was-liegt-in-diesem-repository)
- [Hardware](#hardware)
- [Verdrahtung](#verdrahtung)
- [Was kann ich anschließen?](#was-kann-ich-anschließen)
- [Firmware flashen (ohne Arduino IDE)](#firmware-flashen-ohne-arduino-ide)
- [Erster Start](#erster-start)
- [Bedienung](#bedienung)
- [Funktionsweise](#funktionsweise)
- [Firmware selbst kompilieren](#firmware-selbst-kompilieren)
- [Test auf Schrittverluste](#test-auf-schrittverluste)
- [Lizenz und Haftungsausschluss](#lizenz-und-haftungsausschluss)

---

## Funktionen

- **2, 3 oder 4 Achsen** (X, Z, U, W), in den Einstellungen wählbar
- **Hardware-Zählung:** Die Pulszähler (PCNT) des ESP32 werten die A/B-Signale direkt im Chip aus,
  jede Flanke zählt (4-fach) – keine Schrittverluste durch beschäftigte Software, 0 % CPU-Last fürs Zählen
- Standard **200 Impulse/mm (5-µm-Maßstäbe)**, Vorgabe für 1 µm, eigene Werte je Achse
- **10 Werkzeuge (T1–T10)** mit eigenen Versätzen; T1 ist das Referenzwerkzeug
- **ABS / INC je Achse** – z. B. Z im Kettenmaß, während X absolut bleibt
- **Radius / Durchmesser** für den Planschlitten
- **Oberschlitten-Helfer** für Kegel und Gewinde (Winkel → ΔX / ΔZ)
- Anzeige in **mm oder Zoll**
- **SAVE** speichert Versätze, aktives Werkzeug und Maßstabsstände dauerhaft (NVS-Flash)
- **Verbindungsanzeige:** grüner/roter Punkt, Banner „CONNECTION LOST“, Warnton
- Oberfläche passt sich Handy (hochkant) und iPad an; lässt sich als App auf den Startbildschirm legen

> Die Knöpfe mit langem Drücken (SAVE, Zahnrad, 2X/3X/4X, Achsrichtung) sind für Touchscreens
> gemacht. Nimm ein Handy oder Tablet – mit der Maus geht das lange Drücken nicht.

![Weboberfläche auf dem iPad (quer) mit drei Achsen](images/webui_ipad.png)

*Hauptanzeige: iPad im Querformat. Darunter dieselbe Oberfläche am Handy.*

<p align="center">
  <img src="images/webui_portrait.png" alt="Weboberfläche am Handy, hochkant" width="16%">
  <img src="images/webui_landscape.png" alt="Weboberfläche am Handy, quer" width="80%">
</p>


---

## Was liegt in diesem Repository

| Ordner | Inhalt |
|---|---|
| [`firmware/ESP32_Lathe_DRO/`](firmware/ESP32_Lathe_DRO/) | Arduino-Quelltext (`.ino`) |
| [`firmware/bin/`](firmware/bin/) | Fertige Dateien zum Flashen (siehe [Flashen](#firmware-flashen-ohne-arduino-ide)) |
| [`hardware/kicad/`](hardware/kicad/) | **Empfohlene Platine** – KiCad-10-Projekt und [Schaltplan als PDF](hardware/kicad/DRO_schematic.pdf) |
| [`hardware/kicad/fabrication/`](hardware/kicad/fabrication/) | Gerber, Stückliste und Bestückungsliste für JLCPCB, [Bestellhinweise](hardware/kicad/fabrication/ORDERING.md) |
| [`hardware/fusion-legacy/`](hardware/fusion-legacy/) | Erste Platinenversion aus Fusion – **ohne Pull-up-Widerstände und ohne Klemme für den Ein/Aus-Schalter**, siehe [README](hardware/fusion-legacy/README.md) |
| [`case/`](case/) | Gehäuse: Fusion-Konstruktion [`DRO_Gehaeuse.f3d`](case/DRO_Gehaeuse.f3d) (Gehäuse, Deckel, Alublech, Platinenmodell, CAM-Einrichtung), Gehäuse und Deckel für SolidCraft [`DroGehaeuse.sc`](case/DroGehaeuse.sc), 3D-Druckdateien (STL und 3MF) und das Alublech für die Sub-D-Buchsen (DXF, STEP, STL) |
| [`docs/diagram/`](docs/diagram/) | Systemdiagramm (Excalidraw-Quelle und SVG) |
| [`images/`](images/) | Fotos und Ansichten |

---

## Hardware

![KiCad-Platine mit ESP32, Ein/Aus-Schalter und Testkabel](images/pcb_kicad_top.jpg)

### Teile

- **Platine** aus [`hardware/kicad/`](hardware/kicad/), 130 × 80 mm, 2 Lagen. JLCPCB kann die
  SMD-Teile auf der Unterseite bestücken (U1, U2, R1–R8, C1, C2); alles andere ist bedrahtet und
  leicht von Hand zu löten. Details und Teilenummern: [ORDERING.md](hardware/kicad/fabrication/ORDERING.md).
- **ESP32 DevKit V1, 30 Pins** (ESP32-WROOM-32). Die Antenne zeigt nach außen über die Platinenkante.
  ⚠️ Das DevKit V1 gibt es mit 30, 36 und 38 Pins. Die Platine passt **nur zur 30-Pin-Version**
  (15 Pins pro Seite, Reihenabstand 25,4 mm) – bei den 36- und 38-Pin-Boards liegen die GPIOs an
  anderen Stellen. Vor dem Kauf die Pins zählen.
- **Maßstäbe** mit 5-V-TTL-Ausgang (A/B), z. B. Glasmaßstäbe oder Magnetband-Leseköpfe, bis zu vier.
- **5-V-Netzteil** mit Hohlstecker **5,5 × 2,1 mm, Mitte Plus** (≥ 2 A empfohlen) und ein **Ein/Aus-Schalter** fürs Gehäuse.
  Ich verwende ein Mean Well GST18A05-P1J (5 V, 3 A). Auf der Platine sitzt eine Hohlbuchse DC-005 für Stecker 5,5 × 2,1 mm; Stecker mit 5,5 × 2,5 mm sitzen darauf zu locker.
- **Sub-D-9-Einbaubuchsen** für die Maßstäbe, Kabel zu den JST-XH-Buchsen auf der Platine.
- **Gehäuse:** [`case/Gehaeuse.stl`](case/Gehaeuse.stl) und [`case/Deckel.stl`](case/Deckel.stl)
  (auch als 3MF); den Deckel ohne Schrift gibt es als [`case/Deckel_ohne_Schrift.stl`](case/Deckel_ohne_Schrift.stl) (auch als 3MF).
  Die bearbeitbare Fusion-Konstruktion ist [`case/DRO_Gehaeuse.f3d`](case/DRO_Gehaeuse.f3d);
  [`case/DRO_Gehaeuse_Deckel.f3d`](case/DRO_Gehaeuse_Deckel.f3d) enthält nur Gehäuse und Deckel (ohne Platinenmodell und CAM-Einrichtung); die Schrift auf dem Deckel lässt sich in der Zeitleiste unterdrücken.
  Für [SolidCraft](https://github.com/tangency-labs/solidcraft) gibt es Gehäuse und Deckel als [`case/DroGehaeuse.sc`](case/DroGehaeuse.sc), mit Verlauf und Parametern ([Bild](#gehäuse-in-solidcraft-und-fusion)).
  Wie das Gehäuse gebaut und gedruckt wird: [Video](https://www.youtube.com/watch?v=JSoUT4cyio0).
- **Alublech** als Halter für die Sub-D-Buchsen, laut Modell 135,6 × 14,8 × 2,45 mm:
  [`case/Alublech.dxf`](case/Alublech.dxf) als 2D-Kontur zum Zuschneiden (Ansicht von außen), dazu [`Alublech.step`](case/Alublech.step) und
  [`Alublech.stl`](case/Alublech.stl).

#### Bauteilliste

| Bauteil | Anzahl | Typ / Wert | LCSC |
|---|---|---|---|
| Platine | 1 | KiCad-Gerber, 130 × 80 mm, 2 Lagen | – |
| R1–R8 | 8 | 10 kΩ 1 % 0805 (bestückt JLCPCB) | C17414 |
| C1, C2 | 2 | 100 nF X7R 0805 (bestückt JLCPCB) | C49678 |
| U1, U2 | 2 | SN74LVC14ADR, SOIC-14 (bestückt JLCPCB) | C133541 |
| U3 | 1 | ESP32 DevKit V1, **30 Pins** (ESP32-WROOM-32) | – |
| – | 2 | Buchsenleiste 1 × 15, Raster 2,54 mm (für U3, empfohlen) | – |
| J1, J2, J3, J5 | 4 | JST B5B-XH-A, 5-polig | C157991 |
| – | bis 4 | JST-XH-Gehäuse XHP-5 + Crimpkontakte SXH-001T-P0.6 (Kabel zur Sub-D-Buchse) | – |
| J4 | 1 | Hohlbuchse DC-005 für Stecker 5,5 × 2,1 mm (z. B. XKB DC-005-5A-2.0) | C381116 |
| J6, J7 | 2 | Schraubklemme 3-polig, 5,08 mm (TE 282837-3) | C589616 |
| J8, J9 | 2 | Schraubklemme 4-polig, 5,08 mm (TE 282837-4) | C5172818 |
| J10 | 1 | Schraubklemme 2-polig, 5,08 mm (TE 282837-2) | C592976 |
| – | 1 | Ein/Aus-Schalter fürs Gehäuse (an J10; ohne Schalter eine Drahtbrücke) | – |
| – | bis 4 | Sub-D-9-Einbaubuchse für die Maßstäbe | – |
| – | 1 | Netzteil 5 V, ≥ 2 A, Hohlstecker 5,5 × 2,1 mm, Mitte Plus (z. B. Mean Well GST18A05-P1J) | – |
| – | 1 | Gehäuse und Deckel aus dem 3D-Drucker ([`case/`](case/)) | – |
| – | 8 | Schraube M3 × 8 für die Platine (oder M2-Schraube mit Gewindeeinsatz und Unterlegscheibe) | – |
| – | 1 | Alublech als Halter für die Sub-D-Buchsen, 135,6 × 14,8 × 2,45 mm ([`case/Alublech.dxf`](case/Alublech.dxf)) | – |

R, C und U1/U2 bestückt JLCPCB auf der Unterseite, alles andere lötest du selbst.
Bestellung bei JLCPCB und Hinweise zum Upload: [ORDERING.md](hardware/kicad/fabrication/ORDERING.md).

![Gehäuse offen mit Platine und Steckern](images/dro_case_open.jpg)

### Platine im Gehäuse befestigen

Die Platine (Löcher 3,3 mm) liegt auf acht Abstandszylindern im Gehäuse. Die Bohrungen in den
Zylindern sind 2,5 mm groß und 7 mm tief.

- **Einfach:** M3-Schrauben (z. B. M3 × 8) direkt in den Kunststoff drehen und mit etwas Kleber sichern.
- **Besser:** M2-Gewindeeinsätze zum Einschmelzen verwenden. So lässt sich die Platine beliebig oft
  aus- und einbauen. Übliche Einsätze (3,6 mm Außendurchmesser) brauchen eine 3,2-mm-Bohrung.
  Die Zylinder haben 6 mm Durchmesser, damit bleiben 1,4 mm Wand. Die Bohrung entweder aufbohren oder
  gleich im CAD ändern: in Fusion ([`case/DRO_Gehaeuse_Deckel.f3d`](case/DRO_Gehaeuse_Deckel.f3d)) das Maß `d22`,
  in SolidCraft ([`case/DroGehaeuse.sc`](case/DroGehaeuse.sc)) den Parameter `traeger_loch_d`.
  Unter die M2-Schrauben gehören Unterlegscheiben.

### Gehäuse in SolidCraft und Fusion

![Das Gehäuse in SolidCraft (links) und in Fusion (rechts)](images/case_solidcraft_fusion.png)

Dasselbe Gehäuse in SolidCraft (links) und in Fusion (rechts). Die SolidCraft-Datei ist ein Nachbau mit
gleichen Maßen, enthält aber weder Platine noch Alublech oder CAM-Einrichtung.

### Die Platine kurz erklärt

- **J1 / J2 / J3 / J5** (JST-XH, 5-polig): Maßstab-Eingänge X / Z / U / W
- **R1–R8** (10 kΩ nach +5 V): Pull-ups an jeder A/B-Leitung – ohne Maßstab hängt der Eingang
  sonst in der Luft, fängt Störungen ein und die Anzeige zählt Schritte, die es nicht gibt
- **U1, U2** (SN74LVC14A): Schmitt-Trigger-Inverter an 3,3 V mit 5-V-festen Eingängen – sie machen aus
  langsamen, verrauschten Flanken saubere Rechtecke und setzen 5 V auf 3,3 V für den ESP32 um. Dass
  sie das Signal umdrehen, stört nicht: Beide Spuren werden gleich behandelt.
- **J4** Hohlbuchse 5 V → **J10** Ein/Aus-Schalter → +5 V → ESP32 VIN
- **J6–J9** Schraubklemmen: freie GPIOs, +5 V, +3,3 V und GND für spätere Erweiterungen

![Platine unten mit den von JLCPCB bestückten SMD-Teilen](images/pcb_kicad_bottom.jpg)

<p align="center">
  <img src="images/pcb_3d_top.jpg" alt="KiCad-3D-Ansicht oben" width="49%">
  <img src="images/pcb_3d_bottom.jpg" alt="KiCad-3D-Ansicht unten" width="49%">
</p>

[![Schaltplan](images/schematic.svg)](hardware/kicad/DRO_schematic.pdf)

*Schaltplan – Klick öffnet das PDF.*

---

## Verdrahtung

### Maßstab → Sub-D 9 (so im Gehäuse verdrahtet)

| Sub-D-Pin | Signal |
|---|---|
| 2 | GND |
| 4 | GND (Schirm) |
| 6 | Kanal A |
| 7 | +5 V für den Maßstab |
| 8 | Kanal B |

Die Belegung ist von Hersteller zu Hersteller verschieden – **immer das Datenblatt des Maßstabs
prüfen** und vor dem Anschließen nachmessen. A und B vertauscht dreht nur die Zählrichtung um (die
sich auch in den Einstellungen umkehren lässt).

![Sub-D-Buchsen im Gehäuse](images/dro_subd_sockets.jpg)

### Sub-D → JST-XH auf der Platine

| JST-Pin | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Signal | B | GND | +5 V | GND | A |

Gleiche Verdrahtung für alle vier Buchsen (J1, J2, J3, J5). Auf der Lötseite sind die Sub-D-Nummern
gespiegelt – bei den meisten Buchsen stehen sie neben den Lötkelchen eingeprägt.

![Verdrahtung JST-XH zu Sub-D 9: Pin 1 → 8, 2 → 2, 3 → 7, 4 → 4, 5 → 6](images/wiring_jst_subd_de.svg)

![Verdrahtung einer Sub-D-Buchse](images/dro_wiring_subd.jpg)

### Achsen → ESP32-Eingänge

| Achse | Buchse | Kanal A | Kanal B |
|---|---|---|---|
| X | J1 | GPIO 32 | GPIO 33 |
| Z | J2 | GPIO 25 | GPIO 26 |
| U | J3 | GPIO 27 | GPIO 14 |
| W | J5 | GPIO 19 | GPIO 18 |

### Freie Klemmen

| Klemme | Belegung |
|---|---|
| J6 | GPIO 23, GND, +5 V |
| J7 | GPIO 4, GPIO 17, GPIO 5 |
| J8 | +3,3 V, GND, GPIO 21, GPIO 22 |
| J9 | +5 V, +3,3 V, GND, GND |
| J10 | Ein/Aus-Schalter (zwischen Hohlbuchse und +5 V) |

Die Belegung ist jeweils ab Pin 1 angegeben. **Achtung bei Platinen aus den Gerber-Dateien bis Dezember 2026:**
Dort sind an J7 die Aufdrucke für Pin 2 und Pin 3 vertauscht. Pin 2 ist GPIO 17 (TX2), Pin 3 ist GPIO 5,
auch wenn der Aufdruck es umgekehrt zeigt. In den aktuellen Gerber-Dateien ist das korrigiert.

---

## Was kann ich anschließen?

An jede Achse passt ein Maßstab oder Drehgeber mit zwei um 90° versetzten Rechtecksignalen A und B,
versorgt mit 5 V.

- Hinter jeder Buchse sitzt ein Schmitt-Trigger SN74LVC14A an 3,3 V. Er erkennt High spätestens ab
  2,0 V und Low frühestens unter 0,6 V und verträgt am Eingang bis 5,5 V
  ([TI-Datenblatt](https://www.ti.com/lit/ds/symlink/sn74lvc14a.pdf), Abschnitte 6.3 und 6.7).
- Die Platine versorgt den Geber mit **5 V** (Sub-D-Pin 7). Geber, die mindestens 8 V brauchen,
  laufen daran nicht.
- **Platine V1** (erste Version aus Fusion, [`hardware/fusion-legacy/`](hardware/fusion-legacy/))
  hat keine Pull-up-Widerstände. **Platine V2** (KiCad, [`hardware/kicad/`](hardware/kicad/)) hat
  10 kΩ nach +5 V an jeder A/B-Leitung (R1–R8).
- Ausgewertet werden nur A und B. Ein **Referenz- oder Nullimpuls** (Z, R, Referenzmarke auf dem
  Glasmaßstab) wird nicht genutzt: Diese Ader nicht anschließen und ihr Ende isolieren, den Nullpunkt setzt man an der Anzeige von Hand.

### Welcher Ausgang geht?

| Ausgang des Gebers | ohne Pull-up (Platine V1) | mit Pull-up 10 kΩ (Platine V2) | Lösung, wenn es nicht geht |
|---|---|---|---|
| TTL / Push-Pull, 5 V (z. B. Glasmaßstab, Magnetbandleser) | ✅ | ✅ | – |
| NPN, offener Kollektor (an 5 V betrieben) | ❌ das High fehlt, zählt unzuverlässig | ✅ | V1: je 10 kΩ im Sub-D-Stecker von Pin 6 und Pin 8 nach Pin 7 (+5 V), siehe [Pull-ups für Platine V1](#pull-ups-für-platine-v1) |
| Leitungstreiber 5 V / RS422 (A+, A−, B+, B−) | ✅ nur A+ und B+ | ✅ nur A+ und B+ | bei langen Kabeln oder Störungen: Differenzempfänger AM26C32 mit 120 Ω, siehe [RS422](#rs422-a-a-b-b) |
| PNP-Ausgang (an 5 V betrieben) | ❌ das Low fehlt | ❌ der Pull-up hält den Eingang dauerhaft auf High | V1: je 10 kΩ von Pin 6 und Pin 8 nach Pin 2 (GND). V2: einen Geber mit NPN- oder TTL-Ausgang nehmen |
| HTL bzw. alles, was 8–24 V braucht (Spannungsausgang, Push-Pull, Leitungstreiber) | ❌ | ❌ | einen Geber mit 5-V-TTL- oder NPN-Ausgang nehmen. Mit 8–24 V betrieben **zerstört** der Ausgang U1/U2 |
| Sinus 1 Vss (analog) | ❌ | ❌ | eine Interpolationselektronik mit TTL-Ausgang davorschalten |

![TTL/Push-Pull-Ausgang an der DRO-Platine](images/input_push_pull_de.svg)

### Getestete und geprüfte Geräte

| Gerät | Ausgang | V1 | V2 | Stand |
|---|---|---|---|---|
| [SINO KA35 Glasmaßstab, 5 µm](https://de.aliexpress.com/item/1005008273962334.html) | TTL 5 V, Sub-D 9 | ✅ | ✅ | an beiden Platinen getestet |
| [HYMSEANN MSR5000 Magnetbandleser, 5 µm](https://de.aliexpress.com/item/1005002970111637.html) | TTL 5 V, Sub-D 9 (Pin 9 = R, nicht genutzt) | ✅ | ✅ | an beiden Platinen getestet |
| [Fictory Drehgeber 600 PPR](https://www.amazon.de/dp/B08H185VTT) (Typenschild: E38S6G5-600B-G24N) | NPN, offener Kollektor, 5–24 V | ⚠️ | ✅ | an V2 getestet (480 Impulse/mm, Spindel 5 mm); V1 laut Datenblatt nur mit Pull-ups |
| [Cloweit ZSP3806](https://de.aliexpress.com/item/1005001779290691.html), Variante „NPN-Kollektor“ (Kennbuchstabe C) | NPN, offener Kollektor | ⚠️ | ✅ | laut Datenblatt |
| Cloweit ZSP3806, Variante „5V DIRVE“ (Kennbuchstabe L) | Leitungstreiber 5 V, 8 Adern | ✅ | ✅ | laut Datenblatt |
| Cloweit ZSP3806, Varianten „8-24V …“ (Kennbuchstaben E, F, T) | Ausgang bis zur Versorgungsspannung | ❌ | ❌ | nicht geeignet |

Der getestete Glasmaßstab und der Magnetbandleser hatten dieselbe Sub-D-Belegung wie die DRO (siehe
[Verdrahtung](#verdrahtung)) und ließen sich direkt einstecken.

> [!WARNING]
> **Vor jedem Anschluss die Pinbelegung prüfen**, auch bei einem Gerät, das hier aufgeführt ist. Die
> Belegung kann je nach Hersteller und Ausführung abweichen. Liegen +5 V und GND falsch, kann das
> den Geber oder die Platine zerstören.

### Drehgeber anschließen

<p align="center">
  <img src="images/rotary_encoder_600ppr.jpg" alt="Getesteter Drehgeber 600 PPR, Typ E38S6G5-600B-G24N, NPN, 5–24 V" width="35%">
</p>

Drehgeber haben meist offene Adern. Für die Buchse der DRO braucht man einen Sub-D-9-Stecker:

| Ader (Fictory, Cloweit) | Signal | Sub-D-Pin |
|---|---|---|
| rot | +5 V | 7 |
| schwarz | GND | 2 |
| grün | A | 6 |
| weiß | B | 8 |
| Schirm, falls vorhanden | Schirm | 4 |
| gelb (Z), bei 8 Adern auch braun, grau, orange (A−, B−, Z−) | nicht genutzt | nicht anschließen, Ende isolieren |

In den Einstellungen (**⚙** 0,8 s halten) unter „Linear Scale Resolutions“ die Achse auf
**Custom…** stellen, die Impulse pro mm eintragen und mit **SAVE RESOLUTIONS** speichern:

**Impulse/mm = 4 × PPR ÷ Spindelsteigung in mm**

Beispiel aus dem Test: 600 PPR an einer Spindel mit 5 mm Steigung ergibt 4 × 600 ÷ 5 = 480. Eine
Umdrehung zeigt dann 5 mm an. Anders als ein Maßstab am Schlitten misst ein Drehgeber an der Spindel deren Umkehrspiel nicht mit.

### Pull-ups für Platine V1

![NPN-Ausgang mit offenem Kollektor an der DRO-Platine](images/input_open_collector_de.svg)

Ein offener Kollektor zieht die Leitung nur nach GND. Das High liefert ein Widerstand nach +5 V. Auf
Platine V2 sitzen diese Widerstände schon (R1–R8). Für Platine V1 je einen Widerstand 10 kΩ im
Sub-D-Stecker von Pin 6 (A) und von Pin 8 (B) nach Pin 7 (+5 V) löten.

### RS422: A+, A−, B+, B−

Auf A− läuft dasselbe Signal wie auf A+, nur umgedreht. Ein RS422-Empfänger wertet die Differenz
A+ minus A− aus. Eine Störung, die in das verdrillte Aderpaar einkoppelt, trifft beide Adern gleich
und fällt beim Abziehen heraus, ebenso ein Masseversatz zwischen Geber und Anzeige. Deshalb
vertragen RS422-Geber lange Kabel, auch neben Motoren und Frequenzumrichtern.

Die DRO-Platine hat keinen Differenzempfänger. Es gibt zwei Wege:

1. **Einfach:** A+ an Sub-D-Pin 6, B+ an Pin 8. A− und B− bleiben unbeschaltet: nirgends anschließen,
   auch **nicht an GND** (das schließt einen Treiberausgang kurz), und die Aderenden isolieren,
   damit sie nichts berühren. Ein typischer 5-V-Leitungstreiber liefert auch unter Last
   mindestens 2,5 V High und höchstens 0,5 V Low (AM26LS31,
   [TI-Datenblatt](https://www.ti.com/lit/ds/symlink/am26ls31.pdf), Abschnitt 5.5). Das reicht für
   die Schwellen des 74LVC14. Die Störfestigkeit von RS422 geht dabei verloren, das passt also nur
   für kurze Kabel, die nicht neben Motoren oder Frequenzumrichtern verlegt sind.
2. **Sauber:** Ein Differenzempfänger wie der AM26C32 (vier Kanäle, 5 V,
   [TI-Datenblatt](https://www.ti.com/lit/ds/symlink/am26c32.pdf)) mit je 120 Ω zwischen A+ und A−
   bzw. B+ und B−, zum Beispiel als kleine Adapterplatine zwischen Geber und Sub-D-Buchse.

Beide Wege laufen auf Platine V1 und V2: Leitungstreiber und Empfänger ziehen die Leitung selbst
auf High und Low, die Pull-ups von V2 stören dabei nicht. Getestet sind beide Wege an der DRO noch
nicht.

![RS422-Geber an der DRO-Platine: einfach und mit Differenzempfänger](images/input_rs422_de.svg)

---

## Firmware flashen (ohne Arduino IDE)

Du brauchst einen Windows-PC, ein USB-Kabel (Datenkabel, kein reines Ladekabel) und das ESP32 DevKit.

### 1. Werkzeuge herunterladen

- **Flash Download Tool** von Espressif:
  [espressif.com → Support → Download → Other Tools → „Flash Download Tools“](https://www.espressif.com/en/support/download/other-tools)
  ([Anleitung, englisch](https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html)).
  Entpacken und `flash_download_tool_*.exe` starten – keine Installation nötig.
- **USB-Treiber**, falls Windows für das Board keinen COM-Port anzeigt. Schau auf den kleinen Chip
  neben der USB-Buchse:
  - CP2102 / CP210x → [Silicon Labs CP210x VCP-Treiber](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers)
  - CH340 → [WCH CH341SER-Treiber](https://www.wch.cn/downloads/CH341SER_EXE.html)
- **Die Firmware:** [`firmware/bin/ESP32_Lathe_DRO_v1.0_merged.bin`](firmware/bin/ESP32_Lathe_DRO_v1.0_merged.bin)
  (auf GitHub: Datei öffnen, dann „Download raw file“).

### 2. Flashen

1. **5-V-Netzteil der DRO abziehen** und den ESP32 per USB mit dem PC verbinden.
   Im Geräte-Manager den COM-Port ablesen (z. B. COM3).
2. Flash Download Tool starten. Im ersten Fenster
   **ChipType: ESP32, WorkMode: Develop, LoadMode: UART** wählen → OK.
3. Alles wie im Bild unten einstellen:
   1. Erste Zeile im Reiter **SPIDownload**: Haken setzen, mit „…“
      `ESP32_Lathe_DRO_v1.0_merged.bin` auswählen und als Adresse **`0x0`** eintragen.
      Alle anderen Zeilen ohne Haken.
   2. **SPI SPEED: 40MHz, SPI MODE: DIO**, „DoNotChgBin“ angehakt lassen.
   3. **COM-Port** wählen, **BAUD: 921600** (falls es nicht klappt: 115200).
   4. Beim allerersten Flashen einmal **ERASE** klicken und auf „FINISH“ warten. Das löscht den
      ganzen Flash, auch früher gespeicherte Einstellungen.
   5. **START** klicken und warten, bis im Feld **„FINISH“** steht.
4. **EN** am ESP32 drücken (oder USB kurz abziehen) – der ESP32 startet neu. Fertig.

![Einstellungen im Flash Download Tool](images/flash_tool_settings.png)

<details>
<summary>Alternative: vier Einzeldateien statt der zusammengefassten Datei</summary>

| Datei | Adresse |
|---|---|
| `bootloader.bin` | `0x1000` |
| `partitions.bin` | `0x8000` |
| `boot_app0.bin` | `0xe000` |
| `ESP32_Lathe_DRO_v1.0_app.bin` | `0x10000` |

</details>

<details>
<summary>Alternative für Linux / macOS: esptool</summary>

```
pip install esptool
esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash 0x0 ESP32_Lathe_DRO_v1.0_merged.bin
```

</details>

---

## Erster Start

1. DRO einschalten, Handy oder Tablet mit dem WLAN **`AntonCNC_ESP32-DRO`** verbinden,
   Passwort **`12345678`**.
   Es ist sinnvoll, das Passwort zu ändern: Es steht im Quelltext (`password` oben in der `.ino`),
   dafür muss man die Firmware selbst kompilieren.
2. In Chrome (Android) oder Safari (iPad) **http://192.168.4.1** öffnen. Am Handy funktioniert
   Hochformat am besten.
3. Als App einrichten: Browser-Menü → **„Zum Startbildschirm hinzufügen“ / „App installieren“**.
   Danach die DRO über das neue Symbol starten – sie öffnet im Vollbild ohne Browserleisten.
4. Bildschirm wach halten: Bildschirm-Zeitlimit auf den Höchstwert stellen (oder Android-
   Entwickleroptionen → „Aktiv lassen“ beim Laden). Optional: Android „App anpinnen“ oder iPadOS
   „Geführter Zugriff“.
5. Einstellungen öffnen (**Zahnrad ⚙ 0,8 s gedrückt halten**) und Achsanzahl, Zählrichtung jeder
   Achse und Maßstabsauflösung einstellen.

---

## Bedienung

| Was | Wie |
|---|---|
| Werkzeug wählen | **T1 … T10** in der unteren Leiste antippen. T1 ist das Referenzwerkzeug: Im ABS-Modus sind alle anderen Werkzeuge relativ zu T1 gespeichert – nach einem Neustart T1 neu ankratzen. |
| Achse nullen | Rotes **Z** neben der Achse → mit **YES** bestätigen (nur für das aktive Werkzeug) |
| Wert eingeben | Oranges **I** → Ziffernfeld (mit +/-) → **SET** |
| ABS / INC | Auf den **Achsbuchstaben** tippen: grün = ABS, gelb = INC, je Achse |
| Radius / Durchmesser | **R / D** in der X-Zeile – D zeigt den Durchmesser (×2) |
| Oberschlitten-Helfer | **∠** in der U-Zeile – Winkel, U-Rohwert, daraus ΔX/ΔZ und X/Z kombiniert. Wird nicht gespeichert (nach Neuladen wieder 0). |
| Speichern | **SAVE** etwa 1 s halten bis zum Ton – speichert Versätze, aktives Werkzeug, ABS/INC-Zustand und die Maßstabsstände |
| Einstellungen | **⚙** 0,8 s halten: mm/Zoll, Achsanzahl (1 s halten), Achsrichtung (0,8 s halten), Maßstabsauflösung (5 µm / 1 µm / eigener Wert, **SAVE RESOLUTIONS**) |
| Verbindung weg | Roter Punkt und Banner „CONNECTION LOST“ → Banner antippen lädt neu. Ein stilles automatisches Wiederverbinden gibt es absichtlich nicht. |

---

## Funktionsweise

![Systemdiagramm](docs/diagram/ESP32_Dual_Core_Diagramm.svg)

- **Warum ein ESP32?** Ein 5-µm-Maßstab liefert 200 Zählschritte pro mm – bei 50 mm/s sind das
  10.000 Schritte pro Sekunde und Achse. Ein Arduino Uno hat nur zwei Interrupt-Pins (gebraucht
  würden acht) und kein WLAN; ein ESP8266 hat einen Kern und keinen Hardware-Zähler. Der ESP32 hat
  **Hardware-Pulszähler (PCNT)** und **zwei Kerne**.
- **Kern 1** rechnet: Er liest die Zähler, verrechnet Werkzeugversätze, Durchmesser usw. und schreibt
  die Positionen in einen gemeinsamen Speicher, geschützt durch einen Mutex.
- **Kern 0** betreibt WLAN-Zugangspunkt, Webserver und den WebSocket, der die Positionen an den
  Browser schickt (höchstens 20-mal pro Sekunde, nur bei Änderung, dazu jede Sekunde ein
  Lebenszeichen für die Verbindungsanzeige).
- Die PCNT-Zähler sind 16 Bit breit. Bei ±30.000 Schritten (= 150 mm bei 5 µm) verschiebt ein
  hoch priorisierter Interrupt den Stand in eine 32-Bit-Summe – der Weg ist praktisch unbegrenzt.
- Ein Hardware-Filter verwirft Störimpulse kürzer als 1,25 µs.
- Auflösung, Richtung, Einheit und Achsanzahl liegen im NVS-Flash.

Die Diagramm-Quelle lässt sich auf [excalidraw.com](https://excalidraw.com) öffnen und bearbeiten
([`docs/diagram/ESP32_Dual_Core_Diagramm.excalidraw`](docs/diagram/ESP32_Dual_Core_Diagramm.excalidraw)).

---

## Firmware selbst kompilieren

**Genau diese Versionen** verwenden – die Arduino IDE (2.x) reicht:

| Komponente | Version |
|---|---|
| Boardpaket **esp32 by Espressif Systems** | **2.0.14** – **nicht** 3.x: Dort fehlt der hier genutzte alte PCNT-Treiber, und AsyncTCP läuft instabil |
| [AsyncTCP](https://github.com/dvarrel/AsyncTCP) | 1.1.4 |
| [ESPAsyncWebServer](https://github.com/lacamera/ESPAsyncWebServer) | 3.1.0 |

Board: **ESP32 Dev Module**, Flash 4 MB, Partitionsschema „Default 4MB with spiffs“.
[`firmware/ESP32_Lathe_DRO/ESP32_Lathe_DRO.ino`](firmware/ESP32_Lathe_DRO/ESP32_Lathe_DRO.ino) öffnen,
kompilieren und hochladen. Der Kopf der `.ino` enthält die vollständige technische Beschreibung (englisch).

---

## Test auf Schrittverluste

Achse gegen einen festen Anschlag oder eine Messuhr fahren und nullen. Dann die Achse schnell mehr als
200 mm wegkurbeln (dabei läuft der Zähler bei 150 mm über) und zurück an denselben Anschlag. Die
Anzeige muss wieder 0,00 zeigen.

---

## Lizenz und Haftungsausschluss

- Firmware (`firmware/`): [MIT-Lizenz](LICENSE)
- Hardware, Gehäuse, Diagramm und Bilder (`hardware/`, `case/`, `docs/`, `images/`):
  [CC BY-SA 4.0](LICENSE-hardware)

Dieses Projekt wird ohne jede Gewähr bereitgestellt. Der Autor haftet nicht für Schäden,
Fehlfunktionen oder andere Folgen der Nutzung. Es ist für Hobby- und Versuchszwecke an
Werkzeugmaschinen gedacht – halte die üblichen Sicherheitsregeln ein und prüfe Verdrahtung,
Signalpegel und Maschinenbetrieb jederzeit selbst.

Von **Anton CNC** – [YouTube](https://www.youtube.com/@boessi)
