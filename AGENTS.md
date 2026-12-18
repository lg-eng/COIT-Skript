# AGENTS.md — COIT-Skript

Quarto-Book (`project: book`, HTML, `lang: de`) für den Unterricht **COIT
(Computer- und Informationstechnik)** an der HTL Anichstraße Innsbruck.
Autor: Leopold Götsch, CC BY. Repo: `github.com/lg-eng/COIT-Skript`.

Gegenstand ist der Pflichtgegenstand der Ausbildungsschwerpunkte **B.3** der
Fachschule für Elektronik und Technische Informatik: 3. und 4. Klasse,
2 Semesterwochenstunden je Klasse.

## Die eine Regel

**Der Lehrplan ist die Autorität, nicht die Outline.** Jedes Kapitel, jede Woche,
jede Übung muss auf einen Lehrstoff-Satz aus B.3 zurückführbar sein. Wenn Outline
und Lehrplan einander widersprechen, gilt der Lehrplan. Die Outline
(`Anhang/xx_Outline.qmd`) bleibt als Konzeptdokument stehen, ist aber **nicht mehr
Taktgeber** und wird nur auf ausdrückliche Freigabe geändert.

Konsequenz: keine Themen „weil sie passen", keine ausgebauten Projekterzählungen,
keine Methodenlehre aus Nachbargegenständen. Was nicht im Lehrstoff steht, ist
Zeitreserve — und wird als solche gekennzeichnet, nicht als Pflichtstoff.

## Lehrplan (Quelle, Wortlaut, Nachschlageweg)

- **Rechtsgrundlage:** BGBl. II Nr. 240/2016, **Anlage 1.7**, Abschnitt **B.3
  „Computer- und Informationstechnik"**. Geltende Fassung; der
  Begutachtungsentwurf 2026 (RIS `COO_2026_100_2_1240618.pdf`) enthält für B.3
  denselben Wortlaut.
- **Stundentafel** (Anlage 1.7, I.2): Pflichtgegenstand der Ausbildungsschwerpunkte
  B.1–B.4 = `− − − − 2 2 2 2`, Summe 8 Semesterwochenstunden, Lehrverpflichtungsgruppe I.
  Es sind **keine** Übungsstunden in Klammern ausgewiesen: die Praxis ist im
  Gegenstand enthalten.
- **Lehrstoff:**

| Sem. | KM | Bereich | Lehrstoff |
|---|---|---|---|
| 5. | 5 | Betriebssysteme | Konfiguration, Installation und Wartung eines Betriebssystems |
| 5. | 5 | Programmiersprachen | Dateiverwaltung |
| 5. | 5 | Web- und Netzwerkprogrammierung | Statische HTML-Seiten, Grafikformate, CSS |
| 6. | 6 | Hardwarenahe Programmierung | Software zur Ansteuerung von Peripheriekomponenten |
| 6. | 6 | Web- und Netzwerkprogrammierung | Client-Server-Technologie |
| 7. | 7 | Hardwarenahe Programmentwicklung | Schnittstellenkommunikation zwischen Systemen, Datenerfassung |
| 8. | 8 | Softwareentwicklung | Projektmanagement, Softwaredokumentation |

- **Lehraufgabe KM 7 (wird im Skriptum oft vergessen):** Software für
  Mikrocontroller „erstellen, **in Betrieb nehmen, testen und dokumentieren**".
- **Nachschlageweg:** `ris.bka.gv.at/NormDokument.wxe…` blockt automatisierte
  Zugriffe (auch `curl`). Verlässlich ist der Begutachtungs-PDF-Download plus
  `pdftotext -layout`. RIS-HTML über `Dokumente/BgblAuth/BGBLA_2016_II_240/…`
  funktioniert mit `curl -A "Mozilla/5.0"`; dort steckt Anlage 1.7 als Text.

## Nicht im Lehrstoff — nicht einbauen

Diese Liste ist im Kapitel „Außerhalb des Lehrplans" dokumentiert und bei jedem
neuen Kapitel zu prüfen:

- Peer-to-Peer als Architekturentwurf, Bus/Broadcast-Vergleich (Lehrstoff ist
  „Schnittstellenkommunikation zwischen Systemen", nicht Architekturvergleich).
- Domäne, Active Directory, Serverrollen (Lehrstoff sagt „wesentliche Dienste").
- OTA-Update, Signatur, Token-Authentifizierung.
- **Messtechnik-Theorie, Messunsicherheit, GUM, Aliasing-Herleitung.** Das ist
  MTRS-Stoff. Im MTRS-Skript ist GUM eine Stilregel
  (`02_Scripts/MTRS/Quarto/MTRS-Skript/AGENTS.md`, Abschnitt „Stil") — **nicht**
  in COIT übertragen. „Datenerfassung" heißt hier: Messreihe aufnehmen,
  speichern, übertragen, auswerten — nicht Unsicherheitsbudget.
- Kanban/Sprint-Rollen/Burndown (Lehrstoff nennt nur „Projektmanagement").
- Datenblatt-Elektronik (Strapping-Pins, Linearitätsfehler, MC-Vergleich).
- Die Ausbaustufen A1–A9 der Outline als Strukturelement.

## Umgebung (verbindlich, Stand 22.11.2026)

| Punkt | Stand |
|---|---|
| WSL2 auf den Schüler-PCs | freigegeben, Adminrechte geklärt |
| ESP32 | ein Board pro Schüler:in, ein zweites pro Team für Zwei-Systeme-Übungen |
| Sensor | **DS18B20 (1-Wire) + 4,7 kΩ Pull-up** — einziger Sensor. DHT11 und BME280 sind zu teuer, **nicht einplanen** |
| Abgabe | **MS Teams** (Kanal pro Semester, Aufgabe pro Woche, Portfolio-Ordner pro Schüler:in). Kein GitHub Classroom, kein Schul-GitLab; Git nur lokal ab dem 7. Semester |
| Rolle des ESP32 | **Der ESP32 ist der Server**, der PC ist Entwicklungsumgebung und Client. Seiten aus dem 5. Semester werden ab dem 6. Semester vom Board ausgeliefert |

## Didaktik (gilt für jedes Kapitel)

- **Ein Lehrplan-Stichwort pro Woche.** Nie zwei, nie keines.
- **Jede Theorie hat in derselben Woche eine Übung** mit Nachweis (Datei,
  Screenshot, Protokoll, Video). Ohne Nachweis kein Stoff.
- **Theorie folgt der Übung**, wo möglich: Aufgabe zeigen → scheitern lassen →
  Begriff → lösen.
- **Wochenraster 2 UE:** UE 1 = 5 Wiederholungsfragen + Kurzinput (max. 20 min);
  UE 2 = Übung + Abgabe.
- **Leistung:** 2 Tests pro Semester (15 min), alle 14 Tage
  Mitarbeitsüberprüfung, 1 bewertete Abgabe pro Semester. Vorschlag 40/25/35
  (Nachweise/Tests/Abgabe).
- **Zeitbudget:** 19 Unterrichtswochen je Semester → 38 UE, 152 UE gesamt.
  Kalendergerüst W1–W43, Referenz SJ 2026/27 (Beginn 14.09.2026).

## Aufbau des Buches

Vorbild sind `MTRS-Skript` und `HWE-Skript`: **Teile** für die Gliederung,
**numerierte Kapiteldateien** für den Inhalt, **Anhang** für Planungsunterlagen.

- `index.qmd` — Willkommen (CRLF, unverändert lassen).
- Ein **Teil pro Kompetenzmodul** in `_quarto.yml`, Teil-Titel `"5. Semester —
  <Bereich>"`; darin ein Kapitel pro Bereich, Dateiname `NN.MM_Titel.qmd`
  (Teilnummer.Semesternummer), im Ordner des Bereichs:
  `Betriebssysteme/05.01_Betriebssysteme.qmd`,
  `Mikrocontroller/06.01_Speicher_des_ESP32.qmd`. Weitere Bereiche folgen als
  `05.02_Dateiverwaltung.qmd`, `05.03_HTML_und_CSS.qmd`, `06.02_…` usw.
- `Anhang/` — **Planungsunterlagen, nicht Lehrstoff**: `xx_Appendix.qmd` (Teilseite),
  `xx_Lehrstoffverteilung.qmd` (**das Arbeitsdokument**: Lehrplan-Wortlaut,
  Wochenplan je Semester, UE-Bilanz, Ausschlussliste), `xx_Outline.qmd` (Konzept
  und Arbeitsgrundlage, Denkstand) und `xx_Inhalte_Altstand.qmd` (frühere
  Themenübersicht). Alle drei sind `{.unnumbered}`, Querverweise dorthin als
  normaler Markdown-Link.
- **Kein Outline-Material im Buchteil.** Was Planung ist (Wochenplan, Konzept,
  alte Themenliste), steht im Anhang; der Buchteil enthält nur Lehrstoff.
- **Abgabeordner** nennt jedes Kapitel beim Namen, Muster `04 ESP Speicher` (Thema
  mitlaufend, Leerzeichen erlaubt) — nicht die Kurznamen `01_os/`, `04_mc/` aus
  der alten Ablagestruktur.

## Stil

- Deutsch, kurz und gliederungsartig: Stichpunkte, Tabellen, wenige Absätze.
  Keine Füllwörter, keine langen Einleitungen.
- Kapitel als `# Titel {#sec-…}`, Unterabschnitte `##`/`###` **ohne manuelle
  Nummerierung** — Quarto nummeriert selbst, `## 1. Titel` ergibt „2.2 1. Titel".
- Anker projektweit eindeutig (`{#sec-…}`, `{#tbl-…}`, `{#fig-…}`); jede
  `##`-Überschrift eines Kapitels bekommt einen Anker.
- **Lernziele** als Block direkt nach dem Kapiteltitel, Stichpunkte:
  `**Lernziele**`, Leerzeile, dann `* …`. Verbform wie im HWE-Skript
  („Aufgaben … erklären") — knapp, prüfbar, keine Prosa.
- **Keine `@sec-`-Querverweise auf `{.unnumbered}`-Kapitel** (Anhang) —
  dort normaler Markdown-Link.
- Hinweise und Zeitreserven als Quarto-Callout: `:::{.callout-note}` für
  Sachhinweise, `:::{.callout-tip}` für Vertiefung, `:::{.callout-warning}` für
  Fallen. Titel im Callout als `## …`.
- Größen/Einheiten: „U in V"-Schreibweise wie im MTRS-Skript (nicht „U [V]"),
  Zahlenwert zwischen 1 und 999 mit passendem Vorsatz. Speichergrößen
  entsprechend in kB/MB mit Dezimalkomma (520 kB, 1,25 MB), nicht 1280 KB.
- Bilder: freie Quellen mit Lizenz in der Bildunterschrift; kein Bild erfunden →
  Platzhalter als Blockquote. Schaltpläne/Fritzing-Skizzen eigener Art sind okay.
- Python-Chunks gibt es derzeit keine. Falls welche dazukommen: `#| echo: true`,
  `#| code-fold: true`, `fig-cap` in einfachen Anführungszeichen — und vorher
  klären, ob COIT überhaupt ein Rechenbuch werden soll.
- Code-Blöcke für Arduino/PlatformIO sind **nicht ausführbar** (kein
  PlatformIO im Render): normales ```cpp-Fence, kein Chunk.
- **Werkzeugbezug in Anleitungen:** nur PlatformIO in VS Code — Statusleiste `Build`,
  `Upload`, `Serial Monitor`, `platformio.ini`, TERMINAL-Zeilen `RAM:`/`Flash:`,
  `monitor_filters = esp32_exception_decoder`. Keine Kommandozeilenbefehle
  (`pio run`, `esptool`, `xtensa-esp32-elf-addr2line`) und keine Arduino-IDE-Wege.

## Rendern und Prüfen

- Im Repo-Root: `quarto render` (Quarto 1.10.x). Baut das ganze Buch nach `_book/`;
  `_book/` ist **nicht** versioniert (`.gitignore`), rendern erzeugt also keine
  getrackten Änderungen. Veröffentlicht wird der Branch `gh-pages`
  (`quarto publish gh-pages`), dessen Wurzel den Inhalt von `_book/` enthält.
- Einzelkapitel rendern (`quarto render Mikrocontroller/06.01_X.qmd`) erzeugt Streudateien neben
  den Quellen (`site_libs/`, `*.html`, `*_files/`). `--output-dir` verhindert das
  nicht zuverlässig. Nach dem Testen aufräumen.
- Prüfliste nach jeder Änderung: `quarto render` fehlerfrei · keine `??`-Reste von
  Querverweisen · Tabellen zählen (`<table`) · Überschriftenebenen im HTML kurz
  gegenlesen.
- Markdown-Syntax prüfen, bevor gerendert wird: Pipe-Tabellen brauchen in jeder
  Zeile dieselbe Spaltenzahl, Zellen ohne `|`-Zeichen im Text.

## Git / OneDrive (wichtig)

- Das Repo liegt in OneDrive. `git status`/`git add` können mit `mmap failed` oder
  `index.lock exists` scheitern → Befehl einfach wiederholen.
- OneDrive-Konfliktkopien beim Staging ausschließen:
  `git add -A -- . ':(exclude)*(1)*'`.
- `.quarto/` und `_book/` stehen in `.gitignore` und sind **nicht** getrackt →
  ein Render erscheint nicht mehr als Modifikation. Beide wurden bewusst
  enttrackt (`git rm -r --cached .quarto _book`, Commit nach `baea402`); nicht
  versehentlich wieder stagen.
- Zeilenenden sind gemischt (`Anhang/*.qmd` = LF; `index.qmd`,
  `Mikrocontroller/*.qmd`, `_quarto.yml` = CRLF). Beim Schreiben die Enden der
  jeweiligen Datei erhalten, nicht global normalisieren.
- **Commit nur nach ausdrücklicher Freigabe des Owners.** Nachricht immer in
  dieser Form:

  ```bash
  git commit -m <Commit message here>

  Generated by Mistral Vibe.
  Co-Authored-By: Mistral Vibe <vibe@mistral.ai>
  ```

- Kein `push` ohne Freigabe.

## Stand und offene Punkte

Fertig: `Anhang/xx_Lehrstoffverteilung.qmd` (Lehrplan-Abgleich, Wochenpläne 5.–8.
Semester mit Übung und Nachweis, UE-Bilanz, Ausschlussliste, Material), die
Teil-/Kapitelstruktur in `_quarto.yml` mit ausgelagertem Anhang sowie zwei
Kapitel: `Betriebssysteme/05.01_Betriebssysteme.qmd` (KM 5) und
`Mikrocontroller/06.01_Speicher_des_ESP32.qmd` (KM 6, Speicher des ESP32 mit
Übung Speicher-Labor). **Noch nicht committet.**

Offen (im Kapitel „Offene Punkte" gepflegt):

1. Erster Durchgang: mit dem 5. Semester (3. Klasse) beginnen oder zuerst das
   7./8. Semester (Abschlussarbeit) ausbauen?
2. Servo/Buzzer (W30, 6. Sem) und Oszilloskop (W19, 7. Sem) vorhanden — oder
   Ersatzübung mit Multimeter/Logikanalysator?
3. Teams-Vorlage: wer legt Kanäle und die ~76 Wochenaufgaben an?
4. Bewertungsschlüssel 40/25/35 gegen die schulische Übereinkunft prüfen.
5. `Anhang/xx_Inhalte_Altstand.qmd`: bleibt als Altstand liegen oder wird ersetzt?

## Erste Schritte in einer neuen Session

1. Diese Datei lesen, dann `Anhang/xx_Lehrstoffverteilung.qmd` (Wochenpläne sind
   die Arbeitsgrundlage).
2. Bei Inhaltsfragen zuerst den Lehrplan-Wortlaut prüfen (Abschnitt „Lehrplan"),
   nicht das Konzept im Anhang.
3. Prüfen, ob der Punkt „Nicht im Lehrstoff" verletzt würde — besonders
   Messtechnik-Theorie, die aus MTRS hereinschwappt.
4. Änderungen an `Anhang/xx_Outline.qmd`, `Anhang/xx_Inhalte_Altstand.qmd` oder an
   den Fakten in der Tabelle „Umgebung" nur nach Rückfrage.
