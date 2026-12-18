# COIT — Wochencheckliste nach Lehrplan

Eigenständiges Arbeitsmittel zum Dokument `Anhang/xx_Lehrstoffverteilung.qmd`.
Kein Buchteil, kein Quarto: reines Markdown, lesbar in VS Code, Teams, GitHub und auf Papier.

Taktgeber ist der Lehrplan (BGBl. II Nr. 240/2016, Anlage 1.7, Abschnitt B.3), nicht die
Outline. Ein Lehrplan-Stichwort pro Woche, jede Woche mit Übung und Nachweis.

**Legende:** `[ ]` offen · `[x]` erledigt · *Nachweis* = das, was in Teams abgegeben wird.

## Vor dem Schuljahr

- [ ] WSL2 auf allen Schüler-PCs freigegeben, Adminrechte geklärt
- [ ] ein ESP32-DevKit pro Schüler:in, ein zweites Board pro Team reserviert
- [ ] DS18B20 (1-Wire) und 4,7-kΩ-Widerstände vorhanden — DHT11/BME280 nicht eingeplant
- [ ] Digitalmultimeter je Tisch; Oszilloskop oder Logikanalysator für 7. Semester, W19/W20
- [ ] Breadboards, Jumper, LEDs, Widerstände, Taster, Potentiometer aufgefüllt
- [ ] VS Code mit PlatformIO auf allen PCs, Browser mit DevTools, Python installiert
- [ ] USB-Sticks 16 GB für die Partitionierungsübung (5. Sem., W5)
- [ ] Teams: ein Kanal pro Semester, eine Aufgabe pro Woche (~76), Portfolio-Ordner pro Schüler:in
- [ ] Ablagestruktur je Schüler:in angelegt: `01_os/`, `02_dateien/`, `03_web/`, `04_mc/`, `05_schnittstellen/`, `06_projekt/`

## Prüffragen vor jeder Woche

- [ ] genau **ein** Lehrplan-Stichwort — nie zwei, nie keines
- [ ] Übung in derselben Woche, mit Nachweis; ohne Nachweis kein Stoff
- [ ] Theorie nach der Übung: zeigen → scheitern lassen → Begriff → lösen
- [ ] nichts unterrichtet, was nicht im Lehrstoff B.3 steht
- [ ] Teams-Aufgabe für die Woche angelegt
- [ ] alle 14 Tage: Mitarbeitsüberprüfung (5 min) eingeplant

## Kalendergerüst (Referenz SJ 2026/27)

W-Nummern bleiben, Daten verschieben sich jährlich um ±1–2 Wochen. 43 Kalenderwochen,
19 Unterrichtswochen je Semester.

| Woche | Zeitraum | Besonderheit |
|---|---|---|
| W1 | 14.–18.09. | Schulbeginn |
| W7 | 26.–30.10. | Herbstferien, Nationalfeiertag |
| W8 | 02.–06.11. | Allerseelen (Mo frei) |
| W15 | 21.–25.12. | Weihnachtsferien ab 24.12. (3 Unterrichtstage → Puffer) |
| W16–W17 | 28.12.–08.01. | Weihnachtsferien (bis Mi 06.01.) |
| W23 | 15.–19.02. | Semesterferien (Ende 1. Halbjahr) |
| W27 | 15.–19.03. | Landesfeiertag (Fr) |
| W28 | 22.–26.03. | Osterferien |
| W29 | 29.03.–02.04. | Osterferien bis Mo |
| W34 | 03.–07.05. | Christi Himmelfahrt (Do) |
| W36–W37 | Mai | Pfingstmontag, Fronleichnam |
| W43 | 05.–09.07. | Schulschluss, Zeugnis |

## 5. Semester — KM 5 (3. Klasse)

Lehrstoff: Betriebssysteme (Konfiguration, Installation, Wartung) · Programmiersprachen
(Dateiverwaltung) · Web (statische HTML-Seiten, Grafikformate, CSS).

- [ ] **W1** — Betriebssysteme: Aufgaben, Aufbau, Client vs. Server · *Systeminventar:* PC mit `Get-ComputerInfo`, `lscpu`, `free -h` erfassen, Client-Rolle begründen · Nachweis: `01_os/inventar.md`
- [ ] **W2** — Betriebssysteme: Installation (Client) · *Linux installieren:* WSL2 mit Ubuntu, Benutzer, Erstkonfiguration · Nachweis: Screenshot + `uname -a`
- [ ] **W3** — Betriebssysteme: Konfiguration — Benutzer, Gruppen, Rechte · *Rechte-Labor:* 6 Dateien mit 400/600/644/700/755/777, Zugriff als anderer Benutzer · Nachweis: `rechte.md` mit `ls -l`-Deutung
- [ ] **W4** — Betriebssysteme: Konfiguration — Windows-Konten, UAC, Freigaben · *Konten-Labor:* Standard- und Adminkonto, UAC, Ordnerfreigabe, Vergleich mit Linux · Nachweis: Screenshots + Vergleichstabelle · **Test Nr. 1**
- [ ] **W5** — Betriebssysteme: Konfiguration — Datenträger, Dateisysteme, Partitionen · *USB-Stick teilen:* exFAT + ext4, ext4 in WSL mounten, Daten hin und zurück · Nachweis: `lsblk`/`mount`-Ausgabe
- [ ] **W6** — Betriebssysteme: Konfiguration — Geräte und Treiber · *Gerät anbinden:* USB-Seriell-Treiber, ESP32 als `COMx` und `/dev/ttyUSB0` · Nachweis: Screenshot beider Sichten

*W7 — Herbstferien, Nationalfeiertag (keine Einheit)*

- [ ] **W8** — Betriebssysteme: Dienste — Prozesse, Dienste, Autostart · *Prozess-Labor:* `Get-Process` vs. `ps aux`, Prozess beenden, Dienst starten/stoppen, Autostart abschalten · Nachweis: Prozessbaum + Dienststatus
- [ ] **W9** — Betriebssysteme: Dienste — serverseitig einrichten · *Dienst aufsetzen:* SSH in WSL, Ordner per `http.server` ausliefern, Zugriff vom PC · Nachweis: Request-Log + Zugriffsnachweis
- [ ] **W10** — Betriebssysteme: Wartung — Updates, Backup, Wiederherstellung · *Sicherung mit Restore-Beweis:* `tar`/`robocopy`, rückspielen, `sha256sum` · Nachweis: Backup- und Restore-Protokoll
- [ ] **W11** — Programmiersprachen: Dateiverwaltung — Text schreiben und lesen · *Messreihe schreiben:* 1000 CSV-Zeilen schreiben und zurücklesen · Nachweis: Skript + CSV + Kontrolle
- [ ] **W12** — Programmiersprachen: Dateiverwaltung — strukturierte Daten · *Konfiguration aus Datei:* `config.json` lesen und schreiben, defekte Datei abfangen · Nachweis: Skript + 3 Fehlerfälle
- [ ] **W13** — Programmiersprachen: Dateiverwaltung — Datenstrukturen speichern · *Liste/Dictionary persistieren:* Messwerte als Liste, als JSON auf Platte, wieder einlesen · Nachweis: Vorher/nachher-Vergleich
- [ ] **W14** — Programmiersprachen: Dateiverwaltung — Pfade, Ordner, Fehler · *Datei-Werkzeug:* sortieren, kopieren, umbenennen, Existenz und Rechte prüfen · Nachweis: Skript + Testläufe
- [ ] **W15** — Puffer (3 Unterrichtstage vor Weihnachten) · *Nachhol- und Reparaturwoche:* offene Nachweise W1–W14 schließen · Nachweis: vollständiger Ordner

*W16–W17 — Weihnachtsferien*

- [ ] **W18** — Web: statische HTML-Seiten — Grundgerüst · *Seite bauen:* Überschriften, Absätze, Listen, Tabelle mit Messwerten, Links, Validator · Nachweis: `03_web/seite.html`
- [ ] **W19** — Web: Grafikformate · *Bilder einbinden:* PNG, JPEG, SVG, WebP derselben Grafik, Größe und Qualität vergleichen, Alt-Texte · Nachweis: Vergleichstabelle + `assets/`
- [ ] **W20** — Web: CSS — Selektoren, Box-Modell, Farben, Schrift · *Gestalten:* Farb- und Schriftsystem auf die Seite aus W18 · Nachweis: `style.css` + Screenshot
- [ ] **W21** — Web: CSS — Layout und Benutzerfreundlichkeit · *Layout:* Grid/Flex, Media Query, Kontrast und Fokus prüfen (360/1280 px) · Nachweis: 2 Screenshots + Kontrastwerte
- [ ] **W22** — Web: Abschluss „benutzerfreundlich gestalten" · *Bewertete Abgabe:* vollständige statische Seite mit Tabelle, Bildern, CSS, responsiv, 3-Minuten-Vorstellung · Nachweis: Abgabe + Kurzpräsentation

*UE-Bilanz: Betriebssysteme 9 Wochen (18 UE) · Dateiverwaltung 4 Wochen (8 UE) · Web 5 Wochen (10 UE) · Puffer 1 Woche (2 UE) = 38 UE*

**Semesterabschluss**

- [ ] Test Nr. 1 abgehalten und nachbesprochen
- [ ] Mitarbeitsüberprüfungen alle 14 Tage durchgeführt
- [ ] bewertete Abgabe (W22) benotet, Rückmeldung erteilt
- [ ] Portfolio-Ordner aller Schüler:innen vollständig

## 6. Semester — KM 6 (3. Klasse)

Lehrstoff: Hardwarenahe Programmierung (Software zur Ansteuerung von
Peripheriekomponenten) · Web (Client-Server-Technologie).

Ab W31 ist der ESP32 der Server: er liefert die Seiten aus dem 5. Semester aus, stellt
Messwerte als JSON bereit und nimmt Schaltbefehle entgegen. Der PC bleibt Client und
protokolliert (W35).

- [ ] **W24** — Peripherie: Projekt aufsetzen, erste Ausgabe · *Blink:* PlatformIO-Projekt, Board flashen, LED blinkt, Board-Info über die serielle Schnittstelle · Nachweis: `04_mc/blink/` + Screenshot
- [ ] **W25** — Peripherie: digitale Eingabe · *Taster:* Pull-up/Pull-down, Entprellen, LED folgt Taste, Vorwiderstand berechnet und gemessen · Nachweis: Schaltplan + Foto + Code
- [ ] **W26** — Peripherie: Analogwert erfassen · *Potentiometer:* Rohwert und Spannung ausgeben, Kennlinie aufnehmen · Nachweis: Tabelle + Plot
- [ ] **W27** — Peripherie: Ausgang modulieren · *Dimmen:* PWM 0–100 %, Mittelwert je Stufe mit Multimeter messen · Nachweis: Wertetabelle + Messkurve

*W28 — Osterferien*

- [ ] **W29** — Peripherie: digitaler Sensor am Bus · *DS18B20:* 1-Wire mit 4,7 kΩ, ROM-Adresse auslesen, Temperatur lesen · Nachweis: Messreihe + Adressausgabe · **Test Nr. 3**
- [ ] **W30** — Peripherie: Abschluss · *Bewertete Abgabe:* Sensorwert erfassen, auf LED/Buzzer reagieren, Fehlerfall „Sensor fehlt" · Nachweis: Abgabe + Fehlerprotokoll
- [ ] **W31** — Client-Server: Grundbegriffe · *Beobachten:* HTTP-Anfrage mit DevTools verfolgen, Antwort mit `curl`, IP und Port erklären · Nachweis: Request-/Response-Dump
- [ ] **W32** — Client-Server: serverseitig — statische Seite · *ESP32 als Server:* WLAN verbinden, Seite aus W18 ausliefern, vom Handy im Schulnetz öffnen · Nachweis: Screenshot Handy
- [ ] **W33** — Client-Server: serverseitig — Parameter · *Zustand ändern:* Button/Formular, GET-Parameter, LED schalten, Status zurückmelden · Nachweis: Video + Code
- [ ] **W34** — Client-Server: serverseitig — Daten bereitstellen · *JSON-Endpunkt:* Sensorwert als JSON, Konfiguration lesbar und schreibbar · Nachweis: `curl`-Protokoll + JSON
- [ ] **W35** — Client-Server: clientseitig · *Client schreiben:* Python-Skript am PC fragt den ESP32 ab und protokolliert · Nachweis: Skript + Logdatei
- [ ] **W36** — Client-Server: mehrere Clients, Fehlerfälle · *Robustheit:* 3 gleichzeitige Clients, Server-Log mit Zeitstempel, Verhalten bei Abbruch · Nachweis: Log-Auswertung
- [ ] **W37** — Client-Server: Abschluss · *Bewertete Abgabe:* Server mit zwei Endpunkten + Client-Skript, Inbetriebnahme dokumentiert · Nachweis: Abgabe + Testprotokoll · **Test Nr. 4**
- [ ] **W38** — Peripherie + Server: Werte anzeigen · *Integration:* Sensortemperatur im Browser, Aktualisierung per Abfrage · Nachweis: Video (10 s)
- [ ] **W39** — Peripherie + Server: Aktor schalten · *Integration:* LED/Buzzer über Browser bedienen, Zustand zurückmelden · Nachweis: Code + Nachweis
- [ ] **W40** — Peripherie + Server: Grenzen · *Messreihe:* Abfragerate erhöhen bis Fehler/Latenz auftreten, Grenze dokumentieren · Nachweis: Messprotokoll
- [ ] **W41** — Peripherie + Server: Gesamtaufbau · *Station aufbauen:* Sensor + Aktor + Server auf Breadboard, saubere Verkabelung · Nachweis: Foto + Abnahmeliste
- [ ] **W42** — Ansteuerung + Client-Server: Abschluss · *Demo:* 5-Minuten-Vorstellung je Team, Review-Bogen für ein anderes Team · Nachweis: Demo + Review-Bögen
- [ ] **W43** — Jahresabschluss · *Wiederholung:* Fragekarten zu allen Bereichen des 5./6. Semesters, Lückenliste · Nachweis: Lückenliste

*UE-Bilanz: Peripherie 6 Wochen (12 UE) · Client-Server 7 Wochen (14 UE) · Integration 4 Wochen (8 UE) · Abschluss/Demo 2 Wochen (4 UE) = 38 UE*

**Semesterabschluss**

- [ ] Test Nr. 3 abgehalten und nachbesprochen
- [ ] Test Nr. 4 abgehalten und nachbesprochen
- [ ] bewertete Abgabe (W30 bzw. W37) benotet, Rückmeldung erteilt
- [ ] Station abgenommen (W41), Review-Bögen (W42) eingesammelt
- [ ] Lückenliste (W43) für das 7. Semester übernommen

## 7. Semester — KM 7 (4. Klasse)

Lehrstoff: Schnittstellenkommunikation zwischen Systemen, Datenerfassung.
Lehraufgabe zusätzlich: Software erstellen, **in Betrieb nehmen, testen und dokumentieren**.

- [ ] **W1** — Software für MC erstellen — Ausgangslage · *Aufnehmen:* Code sichten, Build reproduzieren, Aufgabenliste für das Semester · Nachweis: Build-Log + Aufgabenliste
- [ ] **W2** — Software für MC erstellen — Struktur · *Modularisieren:* Treiber-, Logik- und Kommunikationsmodul trennen, Fehlercodes einführen · Nachweis: Diff + lauffähiger Build
- [ ] **W3** — Software testen · *Selbsttest beim Start:* Sensor, WLAN, Flash prüfen, 4 Fehlerfälle provozieren · Nachweis: Testprotokoll
- [ ] **W4** — Software dokumentieren · *Doku anlegen:* README, Pinbelegung, Kommentare, Known Issues · Nachweis: Doku im Abgabeordner · **Test Nr. 1**
- [ ] **W5** — Schnittstellenkommunikation: Protokoll · *Frame entwerfen:* Startzeichen, Nutzdaten, Prüfsumme, Fehlerfälle, Spezifikation auf einer Seite · Nachweis: Spezifikation + Implementierung
- [ ] **W6** — Schnittstellenkommunikation zwischen Systemen · *Board zu Board:* Sender/Empfänger über UART, 10 Hz, Log auf beiden Seiten · Nachweis: Logs + Code

*W7 — Herbstferien, Nationalfeiertag (keine Einheit)*

- [ ] **W8** — Schnittstellen: Fehlerfälle · *Fehlerinjektion:* Leitung trennen, Baudrate verstellen, Prüfsumme verfälschen, Reaktion protokollieren · Nachweis: Fehlerprotokoll
- [ ] **W9** — Schnittstellen: System ≠ nur Mikrocontroller · *PC als zweites System:* ESP32 ↔ PC über USB-Serial, Daten mitschreiben · Nachweis: Mitschnitt + Auswertung
- [ ] **W10** — Datenerfassung: Abtastung · *Abtastrate:* Messreihe mit 0,5/1/5 Hz, Einfluss auf Kurve und Dateigröße · Nachweis: 3 Kurven + Deutung
- [ ] **W11** — Datenerfassung: Zeitstempel und Speicherung · *Log schreiben:* Werte mit Zeitstempel als CSV auf dem Gerät, Download auf den PC · Nachweis: CSV + Download-Nachweis
- [ ] **W12** — Datenerfassung: Auswertung · *Auswerten:* Mittelwert, Streuung, Ausreißer, Diagramm mit Python aus der CSV · Nachweis: Auswertungsskript + Plot
- [ ] **W13** — Datenerfassung: Kalibrierung · *Kalibrieren:* DS18B20 gegen Eiswasser, Offset bestimmen, korrigierte Reihe ausgeben · Nachweis: Kalibrierprotokoll · **Test Nr. 2**
- [ ] **W14** — Datenerfassung über Netzwerk · *Übertragung:* Messwerte per HTTP an den PC, dort in dieselbe Auswertung · Nachweis: Skript + Vergleich der Reihen
- [ ] **W15** — Puffer (3 Unterrichtstage vor Weihnachten) · *Nachholwoche:* offene Nachweise W1–W14 · Nachweis: vollständiger Ordner

*W16–W17 — Weihnachtsferien*

- [ ] **W18** — Software in Betrieb nehmen · *Inbetriebnahmeprotokoll:* Schritt-für-Schritt-Aufbau, Prüfpunkte, Messwerte, Freigabe · Nachweis: Protokoll
- [ ] **W19** — Softwaredokumentation im MC-Projekt · *Doku vervollständigen:* Schnittstellen, Zustandsdiagramm, Testfälle, Änderungsliste · Nachweis: Doku-Paket
- [ ] **W20** — Testen systematisch · *Testfälle:* 8 Testfälle aus der Spezifikation ableiten und abarbeiten · Nachweis: Testfall-Tabelle mit Ergebnis
- [ ] **W21** — Schnittstellen + Datenerfassung zusammen · *Zwei Systeme + PC:* Board A misst, Board B zeigt, PC protokolliert · Nachweis: Aufbau + 3 Logs
- [ ] **W22** — Semesterabschluss · *Bewertete Abgabe:* System aus W21 mit Doku vorstellen (5 min) · Nachweis: Abgabe + Präsentation

*UE-Bilanz: Software erstellen/testen/dokumentieren 4 Wochen (8 UE) · Schnittstellenkommunikation 4 Wochen (8 UE) · Datenerfassung 5 Wochen (10 UE) · Puffer 1 Woche (2 UE) · Inbetriebnahme/Doku/Abschluss 5 Wochen (10 UE) = 38 UE*

**Semesterabschluss**

- [ ] Test Nr. 1 abgehalten und nachbesprochen
- [ ] Test Nr. 2 abgehalten und nachbesprochen
- [ ] bewertete Abgabe (W22) benotet, Präsentation bewertet
- [ ] Doku-Paket und Inbetriebnahmeprotokoll im Portfolio geprüft

## 8. Semester — KM 8 (4. Klasse)

Lehrstoff: Projektmanagement, Softwaredokumentation.
Lehraufgabe: „Methoden der Softwareentwicklung anwenden sowie diese dokumentieren."
Träger ist die Abschlussarbeit.

- [ ] **W24** — Projektmanagement: Projektdefinition · *Anforderungsheft:* Ziel, Funktionen, Nicht-Ziele, Abnahmekriterien · Nachweis: Lastenheft v1
- [ ] **W25** — Projektmanagement: Planung · *Plan erstellen:* Phasen, Arbeitspakete, Termine, Meilensteine, Aufwandsschätzung · Nachweis: Projektplan
- [ ] **W26** — Projektmanagement: Steuerung · *Steuern:* Fortschritt erfassen, Änderung beantragen und einarbeiten, Risikoliste · Nachweis: Wochenbericht + Änderungsliste
- [ ] **W27** — Projektmanagement: Änderungen nachvollziehen · *Versionierung:* Git lokal, Branch, `git diff` als Review, Stand taggen · Nachweis: Diff + Review-Notiz · **Test Nr. 3**

*W28 — Osterferien*

- [ ] **W29** — Softwaredokumentation: Architektur · *Diagramme:* Block-, Zustands- und Sequenzdiagramm zum eigenen Projekt · Nachweis: 3 Diagramme
- [ ] **W30** — Softwaredokumentation: Schnittstellen und Aufbau · *Technische Doku:* Pinbelegung, Schaltplan, Schnittstellenbeschreibung, Datenformat · Nachweis: Doku-Kapitel
- [ ] **W31** — Softwaredokumentation: Benutzer und Inbetriebnahme · *Anleitung schreiben:* Aufbau, Start, Bedienung, Fremdtest durch ein anderes Team · Nachweis: Anleitung + Rückmeldungen
- [ ] **W32** — Methoden anwenden — Umsetzung I · *Arbeitspakete abarbeiten:* Kernfunktion fertigstellen, Testfälle dazu schreiben · Nachweis: Fortschrittsbericht
- [ ] **W33** — Methoden anwenden — Umsetzung II · *Zwischenpräsentation (10 min)* mit Fragen, Plan anpassen · Nachweis: Präsentation + Plan-Update
- [ ] **W34** — Methoden anwenden — Umsetzung III · *Fertigstellen:* Restfunktionen, Fehlerliste abarbeiten · Nachweis: Fehlerliste
- [ ] **W35** — Methoden anwenden — Abnahme · *Abnahmetest:* Testfälle aus dem Lastenheft durchführen, Protokoll ausfüllen · Nachweis: Abnahmeprotokoll
- [ ] **W36** — Softwaredokumentation: Testprotokoll · *Doku schließen:* Testprotokoll, Änderungsliste, Known Issues, Fazit · Nachweis: Doku-Paket v1
- [ ] **W37** — Softwaredokumentation: Endfertigung · *Abgabepaket:* PDF erzeugen, Stand taggen, Portfolio-Ordner vollständig · Nachweis: Abgabe (vollständig)
- [ ] **W38** — Projektmanagement: Präsentation · *Abschlusspräsentation Teil 1* (10 min + 5 min Fragen) · Nachweis: Bewertungsbogen
- [ ] **W39** — Projektmanagement: Präsentation · *Abschlusspräsentation Teil 2* + Ausstellung/Demo · Nachweis: Bewertungsbogen
- [ ] **W40** — Wiederholung KM 5–KM 8 · *Repetitorium:* Fragenkatalog zu allen Bereichen, gegenseitige Abfrage · Nachweis: Karteikarten
- [ ] **W41** — Prüfungsvorbereitung · *Fachgespräch simulieren:* 15 min, zwei Durchgänge pro Person · Nachweis: Feedbackbogen
- [ ] **W42** — Abschluss · *Einzelgespräche:* Portfolio-Sichtung, Bewertung, Ausblick · Nachweis: Bewertungsblatt
- [ ] **W43** — Schulschluss · *Zeugnis und Ausblick:* Wege nach der Fachschule, Feedback zum Unterricht · Nachweis: Feedbackbogen

*UE-Bilanz: Projektmanagement 4 Wochen (8 UE) · Softwaredokumentation 3 Wochen (6 UE) · Umsetzung/Abnahme 6 Wochen (12 UE) · Präsentation 2 Wochen (4 UE) · Wiederholung/Prüfung 4 Wochen (8 UE) = 38 UE*

**Semesterabschluss**

- [ ] Test Nr. 3 abgehalten und nachbesprochen
- [ ] Abgabepaket (W37) vollständig, Stand getaggt
- [ ] Abschlusspräsentation (W38/W39) bewertet
- [ ] Portfolio-Sichtung (W42) abgeschlossen, Bewertung dokumentiert

## Nicht im Lehrstoff — geprüft ausschließen

Jede Zeile abhaken heißt: geprüft, dass dieses Thema **nicht** als Pflichtstoff im
Unterricht landet (Vertiefung, Zusatzaufgabe oder Wahlfach sind möglich).

- [ ] Peer-to-Peer als Architekturentwurf, Bus/Broadcast-Vergleich — Lehrstoff fordert „Schnittstellenkommunikation zwischen Systemen", nicht Architekturvergleich
- [ ] Domäne, Active Directory, Serverrollen — Lehrstoff sagt „wesentliche Dienste", nicht Verzeichnisdienste
- [ ] OTA-Update, Signatur, Token-Authentifizierung — im B.3 nicht genannt
- [ ] Kanban/Sprint-Rollen, Burndown — „Projektmanagement" genügt als einfacher Projektplan
- [ ] Ausbaustufen A1–A9, Leitprojekt „Sensorstation" als Struktur — Konzept-Ebene, nicht Lehrplan
- [ ] Datenblatt-Elektronik (Strapping-Pins, Linearitätsfehler, MC-Vergleich) — B.3 nennt nur „Peripheriekomponenten"
- [ ] Messtechnik-Theorie (Messunsicherheit, GUM, Aliasing-Herleitung) — MTRS-Stoff, nicht COIT
- [ ] Fertige Kommandozeilen-Abkürzungen statt PlatformIO — Anleitungen nur über VS Code: `Build`, `Upload`, `Serial Monitor`, `platformio.ini`

## Offene Punkte

- [ ] **Erster Durchgang:** mit dem 5. Semester (3. Klasse) beginnen oder zuerst das 7./8. Semester (Abschlussarbeit) ausbauen?
- [ ] **Zusatzhardware:** Servo/Buzzer für 6. Sem. W30 und Oszilloskop für 7. Sem. W19 vorhanden — oder Ersatzübung mit Multimeter/Logikanalysator?
- [ ] **Teams-Vorlage:** wer legt Kanäle und die ~76 Wochenaufgaben an?
- [ ] **Bewertungsschlüssel** 40/25/35 gegen die schulische Übereinkunft prüfen
- [ ] **Abgabeordner-Benennung** klären: `01_os/`, `04_mc/` (dieses Dokument) gegen „04 ESP Speicher" (AGENTS.md) — eine Variante projectweit festlegen

## Quellen

- Lehrplan: BGBl. II Nr. 240/2016, Anlage 1.7, Abschnitt B.3 „Computer- und Informationstechnik"
- Arbeitsdokument: `Anhang/xx_Lehrstoffverteilung.qmd` (Wochenpläne, UE-Bilanz, Ausschlussliste)
- Projektregeln: `AGENTS.md` (Umgebung, Didaktik, Ablage, Werkzeugbezug)
