# Spezifikation: VfB Ulm Video-Tagger

## Ziel
Ein Offline-Tool zur Videoanalyse eigener Floorball-Spiele (Großfeld und Kleinfeld).
Das Video läuft in einem eigenen Fenster auf Bildschirm 2, die Erfassung im
Steuerfenster auf Bildschirm 1. Jede Eingabe erhält automatisch die exakte
Videozeit. Erfasst werden Reihenwechsel, Schüsse, Tore, Bullys, Strafen und
Ballbesitzketten (wer passt zu wem), daraus entstehen Spielerstatistik,
Passmatrix, Passnetzwerk pro Reihe und Reihenvergleich.

Ziel-Aufwand: ein komplettes Spiel in zwei Durchgängen, insgesamt unter 3 Stunden.

## Umsetzung in vier Schritten
Bitte in dieser Reihenfolge bauen und nach jedem Schritt auf mein OK warten:
1. Videofenster und Tastatursteuerung
2. Setup-Bildschirm und Durchgang 1
3. Durchgang 2 (inkl. automatischer Reihenanzeige)
4. Auswertung und Export

Weise vor Schritt 1 auf Unklarheiten oder technische Probleme in dieser
Spezifikation hin (insbesondere Zwei-Fenster-Prinzip unter file://).

## Technik
- Eine einzelne HTML-Datei (HTML/CSS/JS, keine Build-Tools), läuft in Chrome.
- Komplett offline. Videos werden lokal per Dateiauswahl geöffnet (liegen auf
  D:\VfB_Ulm_Videos), nichts wird hochgeladen.
- Eigenständig: Der Tagger läuft auf jedem Gerät nur mit `videotagger.html`
  und `exceljs.min.js`. Kein Zugriff auf andere Ordner oder Projekte,
  keine gemeinsamen Dateien. Einzige optionale Online-Funktion ist der
  Abrufversuch beim Saisonmanager-Import; alles funktioniert auch ohne
  Internet.
- Falls Chrome bei Start per file:// Probleme mit dem zweiten Fenster oder den
  Video-Blob-URLs macht: Start über einen lokalen Server
  (z. B. `python -m http.server`) dokumentieren und eine start.bat beilegen.

## Zwei-Fenster-Architektur
- Steuerfenster = Hauptseite. Button „Videofenster öffnen“ öffnet per
  window.open('', 'video') ein leeres Fenster, dessen DOM das Steuerfenster
  selbst aufbaut (ein <video>-Element, schwarzer Hintergrund, Overlay mit
  Videozeit, aktuellem Drittel und aktueller Reihe).
- Das Steuerfenster hält eine direkte Referenz auf das <video>-Element und
  steuert es (play, pause, currentTime, playbackRate). Kein postMessage nötig.
- Tastenkürzel müssen in BEIDEN Fenstern funktionieren: keydown-Listener in
  beiden Fenstern registrieren, die dieselbe Funktion aufrufen. Egal welches
  Fenster den Fokus hat, jede Eingabe wirkt.
- Wird das Videofenster geschlossen, kann es neu geöffnet werden, ohne dass
  Daten verloren gehen; Position im Video bleibt erhalten.

## Ein-Bildschirm-Modus
- Schalter in der Kopfzeile „Zwei Bildschirme | Ein Bildschirm“. Die Wahl
  wird pro Gerät gemerkt (localStorage `vfbTagger.geraet.v1`, try/catch),
  nicht im Spiel. Meldet der Browser nur einen Bildschirm
  (`screen.isExtended === false`), schlägt das Tool beim ersten Start einmal
  „Ein Bildschirm“ vor (ohne Berechtigungsabfrage).
- Wiedergabeschicht gemeinsam: `wirePlayer()` verbindet ein `<video>` und
  die Overlay-Elemente mit dem Player-Zustand, egal ob im Videofenster oder
  im Hauptfenster. Play, Pause, Springen, Tempo, Overlay (Videozeit,
  Drittel, Reihe, laufende Kette, Unterbrechung) und Einblendungen laufen
  über dieselben Funktionen. Tastenkürzel sind identisch.
- Wechsel: Position, Tempo und Play/Pause bleiben erhalten; ein offenes
  Videofenster wird geschlossen, das Video läuft im Hauptfenster an
  derselben Stelle weiter (dieselbe Datei, kein erneutes Wählen). Zurück zu
  „Zwei Bildschirme“ über „Videofenster öffnen“; das Video geht dort an
  derselben Stelle weiter. Die laufende Kette und alle Daten bleiben
  unberührt.
- Layout: Video links (breites Fenster) bzw. oben (hochkant/schmal), so
  groß wie möglich (bei 1366 × 768 etwa 63 % der Breite, bei 1920 × 1080
  etwa 74 %). Daneben die Erfassung kompakt (Spielerbuttons in Formation,
  Start/Ende, laufende Kette, letzte Aktion, Reihen- und Ereignisbuttons,
  Hilfetexte ausgeblendet; Zeitanzeige und Fortschrittsbalken in einer
  Zeile). Die Ereignisliste ist eine einklappbare Schublade von rechts
  (Knopf „Liste ▸“, Standard: eingeklappt). Geprüft: Durchgang 1 und 2
  passen bei 1366 × 768 (auch mit nur ~650 px Innenhöhe des Browsers)
  ohne Scrollen.
- Das Video liegt außerhalb der Reiter und wird nur per CSS positioniert
  (Chrome hält ein Video an, wenn es im DOM verschoben wird). Setup und
  Auswertung verdecken es; zurück in der Erfassung steht es wieder an
  derselben Stelle. Läuft eine Playlist (Experiment), schwebt das Video in
  der Auswertung oben rechts über der Playlist.
- Theatermodus: Taste `Z` (ohne Strg; Strg+Z bleibt Rückgängig) oder
  Doppelklick aufs Video vergrößert das Video auf fast das ganze Fenster,
  unten bleibt eine schmale Leiste mit Drittel, Reihe, laufender Kette und
  letzter Aktion. Alle Erfassungstasten wirken weiter; nochmal `Z` zurück.
  Nur im Ein-Bildschirm-Modus in der Erfassung; im Videofenster bleibt
  Doppelklick = Vollbild. Für mehr Fläche zusätzlich F11 (Browser-Vollbild).

## Standard- und Experimentmodus
- Schalter in der Kopfzeile „Standard | Experiment“, Standard ist
  voreingestellt; pro Gerät gemerkt (localStorage, try/catch). Im
  Experimentmodus steht das Abzeichen „β Experiment“ in der Kopfzeile, und
  jede experimentelle Spalte, Zeile oder Fläche trägt „β“ (Bildschirm und
  Excel).
- Standard: genau die Funktionen der Analyse Heidelberg-Mannheim
  (20.10.2026) mit denselben Zahlen. Experiment: zusätzlich alle neuen,
  noch nicht im Echtbetrieb getesteten Funktionen. Neue Funktionen kommen
  immer zuerst in den Experimentmodus und werden einzeln übernommen.
- Ein Modus steuert nur Darstellung und Berechnung. Spieldaten (Ereignisse,
  Setup, JSON-Sicherung) sind in beiden Modi identisch; ein Wechsel ist
  jederzeit möglich, ohne Datenverlust und ohne Neuladen des Videos. Die
  Setup-Felder Drittellänge/Verlängerung sind im Standard ausgeblendet, ihre
  Werte bleiben gespeichert.
- Excel im Experimentmodus: Dateiname mit `_experiment`, in jedem Blatt
  oben rot „Experimentmodus – enthält ungetestete Kennzahlen“ (Statistik-
  Blätter und Passmatrix am Titel in A1, Kennzahlen-Blätter in Zeile 4,
  Ereignisse in H1).
- Funktions-Schalter im Code: zentrale Liste `FEATURES`; eine Funktion ist
  aktiv, wenn ihr Wert `'standard'` ist oder der Experimentmodus läuft.
  Übernehmen in den Standard = Wert auf `'standard'` setzen.

| Schalter | Modus | Inhalt |
|---|---|---|
| `erweiterteKennzahlen` | Experiment | Unterreiter „Erweiterte Kennzahlen“ (alle Blöcke); Spielertabelle CF, CA, CF %, CF % rel., Ballbesitzanteil, Konter verursacht; Reihenvergleich CF %, Ballbesitzanteil, längste Phase, Konter gegen uns, Gegenpressing, CA/10 je Schichtphase; Passnetzwerk „beteiligt an %“; Plausibilitätscheck „> 8 s zwischen zwei Kontakten“ |
| `spielzeitGeschaetzt` | Experiment | Setup-Felder Drittellänge/Verlängerung; Spalte „Spielzeit (gesch.)“; „/10“ auf geschätzte Spielzeit (sonst Eiszeit); Spaltenname „Eiszeit (Video)“ (sonst „Eiszeit“). Die Erweiterten Kennzahlen rechnen intern immer mit der Schätzung |
| `autoTorPause` | Experiment | Tor/Gegentor bis Bully zählt nicht als Eiszeit (sonst nur O-Unterbrechungen); wirkt auf Eiszeit, Ø Einsatz, Schichtliste, Drittel-Faktor |
| `playlist` | Experiment | Zahlen anklickbar, Schnellauswahl, Playlist mit N/V/Esc, CSV- und ffmpeg-Export |
| `stichprobeN` | Experiment | „n=…“ und Graufärbung bei n < 5 (Bildschirm und Excel inkl. n-Spalten, Zeile „n Ballbesitzketten“, „Anteil“, Pass % der Passmatrix) |
| `kennzahlenExport` | Experiment | Excel: Kennzahlen-Block in den Statistik-Blättern, Reihenvergleich-Spalten ab M, Blätter Corsi/Ballbesitz/Umschalten/Spielstand/Duos/Über-Unterzahl, neue Legendentexte |
| `gegentorAlsSchuss` | Standard | Gegentor ohne Gegnerschuss ±3 s zählt als Gegnerschuss der Reihe (Heidelberg-Mannheim: kein Fall, keine Zahl verändert) |
| `plausiTorOhneBully` | Standard | Plausibilitätscheck „Tor ohne Bully in 3 min“ (nur Hinweis, keine Zahl) |
| `gegnerschussErgebnis` | Experiment | Nach X Ergebnis (gehalten/geblockt/vorbei/Tor) und Blocker erfassen, Nachtragen mit K, Bearbeiten in der Ereignisliste; Blocks, On-Field aufs Tor/FA, Tabellen „Gegnerschüsse nach Reihe“ und „Torhüter“, Fenwick für beide Seiten, Plausibilitätschecks, Excel-Zeilen/-Spalten (siehe „Ergebnis von Gegnerschüssen“) |

| `reaktionsausgleich` | Experiment | Feld „Ausgleich β“ (pro Gerät, Standard 0 s): bei laufendem Video wird von der Videozeit jeder Eingabe Reaktionszeit × Tempo abgezogen; Anzeige „Eingaben −x s“ |
| `loseBaelle` | Experiment | Spalten „Lose Bälle“ und „Rückeroberungen“ (Spielertabelle, Reihenvergleich absolut und /10), Excel-Zeilen und -Spalten |
| `ballbilanz` | Experiment | Tabelle „Ballsicherheit β“ (Ballgewinne, lose Bälle, Fehlpässe, Ballverluste, Ballbilanz, Ballbilanz /10, Ballkontakte, Verluste je 10 Kontakte), Excel-Zeilen |
| `markierungen` | Experiment | Taste M / Knopf „Markieren β“, Ereignistyp `markierung`, Filter in der Ereignisliste, Schnellauswahl „Markierte Szenen“ mit Playlist und Export; im Standard gespeichert, aber unsichtbar |
| `schussort` | Experiment | Schussort per Feldskizze (Abfrage-Stufe und Feldmaße im Setup, Angriffsrichtung je Drittel, Nachtragen mit L, Ort in der Ereignisliste), Plausibilitätschecks, Unterreiter „Schusskarte β“ mit Zonentabelle, Spalten Slot-Anteil/Ø Distanz (Reihen) und Schüsse aus dem Slot/Ø Distanz (Spieler), Excel-Blätter „Schusskarten“ und „Schüsse“; im Standard gespeichert, aber weder abgefragt noch gezeigt |
| `schussartAuto` | Experiment | Schussarten automatisch (Tabelle „Schussarten β“ in der Schusskarte, Excel-Spalte „Schussart“) |
| `paradenAuto` | Experiment | Paradenarten automatisch (Tabelle „Paradenarten β“ in der Schusskarte, Spalten in der Tabelle „Torhüter β“, Excel-Spalte „Nach der Parade“) |
| `reihenmodelle` | Experiment | Auswertungen zu den Reihenmodellen: Tabelle „6er-Gruppen: Besetzungen β“ und Spalte „Pausen in der Rotation“; Kombinationsmatrix V × A (Bildschirm und Excel-Blatt „Kombinationen“). Die Erfassung (6er-Gruppen, Blöcke) und die Einheiten-Zeilen im Reihenvergleich sind Standard |
| `situationsfilter` | Experiment | Auswertung „Situation: Alle / 5 gegen 5 / Überzahl / Unterzahl“ (wirkt auf alle Tabellen und den Excel-Export) und Plausibilitätscheck „Strafe aktiv, aber keine ÜZ/UZ-Reihe auf dem Feld?“ |
| `spielverlauf` | Experiment | Unterreiter „Grafiken β“: Spielverlauf (kumulierte Schussversuche, Tore, Situation, Reihe auf dem Feld, optional Ballbesitz gleitend); Excel-Blatt „Grafiken“ |
| `schichtGrafik` | Experiment | Grafiken: Schicht-Zeitleiste und „Schichtlänge vs. Ergebnis“ |
| `ballbesitzFluss` | Experiment | Grafiken: Ballbesitz-Fluss (Sankey Start → Pässe → Ende) mit Schussquote je Start |
| `duoMatrix` | Experiment | Grafiken: Duo-Matrix (CF %, Plus/Minus, Zeit, Pässe) |
| `torwartAnsicht` | Experiment | Unterreiter „Torwart β“: Karte mit Paradenarten, Fangquote je Zone und Schussart, Gegentore |
| `steckbrief` | Experiment | Klick auf den Namen in der Spielertabelle: Spieler-Steckbrief; Druck/PDF eine A4-Hochseite je Spieler |
| `saison` | Experiment | Hauptreiter „Saison β“: mehrere Spiele, Saisontabellen, Trends, Saison-Schusskarten, Saison-Duo-Matrix, Saison-Excel |
| `highlights` | Experiment | Szenenauswahl „Highlights“ mit Haken je Szene; ffmpeg-.bat wahlweise 16:9 oder 9:16 (Hochformat); Instagram-Hinweis |

Ebenfalls im Standard (harmlos, ohne Schalter): Bully-Warntext „kein
Bullyspieler“; Ein-Bildschirm-Modus (unabhängig vom Betriebsmodus).
Standard seit Update A (17.11.2026), ohne Schalter, weil sie die
Erfassungsstruktur bzw. nur die Videosteuerung betreffen: Penaltys,
zweite ÜZ-/UZ-Reihe (ÜZ 2, UZ 2), Tempo bis 4×, Frame-Schritt.
Ebenso Standard seit dem Zusatz zu Update C (Erfassungsstruktur):
6er-Gruppen mit Rotation und das Blockmodell, einschließlich der
Einheiten-Zeilen im Reihenvergleich (Bildschirm und Excel).

### Prüfung (27.10.2026)
- Standard, Sicherung Heidelberg-Mannheim vom 20.10., Excel gegen
  `VfB_Ulm_2026-10-18_SG_Heidelberg-Mannheim_Auswertung.xlsx`: Blätter
  Gesamt und 1.–3. Drittel – alle ganzen Zahlen (Einsätze, Ballgewinne,
  Ballverluste, Schüsse, Bullys, Pässe, Fehlpässe, +/−, Reihenvergleich)
  identisch; Zeiten ≤ 0,29 s und /10′ ≤ 0,005 abweichend (Rundung der
  Referenz, die aus dem alten Export erzeugt wurde). Passmatrix:
  Gesamtmatrix identisch; Matrizen je Reihe weichen wie seit dem 20.10.
  gewollt ab (Reihe beim Pass statt beim Kettenbeginn). 706 Formeln ohne
  Fehler (HyperFormula).
- Experiment: Prüfwerte vom 27.10. unverändert (Faktoren 0,840/0,842/0,872,
  Schüsse 12/16 · 17/5 · 8/22, CF % 43/77/27, Ballbesitz 8,23/7,33/6,95 min,
  längste Phase 43,1 s, 11 Rückeroberungen, 3 Gegentore ≤ 20 s,
  Gegenpressing 22/87); 782 Formeln ohne Fehler. Eiszeit Reihe 1: Standard
  20:12,8, Experiment 20:10,1 (Tor-Pause).
- Sechsmal Modus und zweimal Anzeige gewechselt: Spieldaten und
  gespeicherter Stand identisch.

## Videodatei (eine Datei pro Spiel)
- Pro Spiel gibt es genau EINE Videodatei (MP4, H.264). Die Kameraabschnitte
  werden vorher zusammengeschnitten. Keine Playlist, kein Dateiwechsel.
- Jedes Ereignis speichert die Videozeit (time = video.currentTime).
- Nach Neuladen der Seite: Video erneut auswählen lassen, anhand von
  Dateiname und Größe den gespeicherten Daten zuordnen und an die letzte
  Position springen.
- Klickbarer Fortschrittsbalken über die gesamte Spieldauer.

## Videosteuerung (Tastatur)
- Leertaste: Play/Pause
- Pfeil links/rechts: 2 s zurück/vor; mit Umschalt: 10 s
- Komma / Punkt: Tempo runter/hoch (0,5x · 0,75x · 1x · 1,25x · 1,5x · 2x ·
  2,5x · 3x · 4x). Ab 4x ist das Video stumm (sonst verzerrter Ton), darunter
  wieder mit Ton. Hohe Tempi sind für Durchgang 1 gedacht; bei 3–4x landen
  Eingaben durch die Reaktionszeit 1–2 s Videozeit zu spät, Wechsel deshalb
  kurz zurückspulen und genau setzen.
- Umschalt + Komma / Umschalt + Punkt: ein Frame zurück / vor (hält das
  Video an). Erkannt über `e.code` (Comma/Period), damit es auf der
  deutschen Tastatur geht (dort liefert Umschalt `;` bzw. `:`); als Ersatz
  auch über die Zeichen `, ; <` bzw. `. : >` mit Umschalt. Die Bildrate wird
  beim Abspielen mit 1x per `requestVideoFrameCallback` gemessen und auf die
  nächstgelegene übliche Rate gerundet (23,976 · 24 · 25 · 29,97 · 30 · 50 ·
  59,94 · 60, sonst ganzzahlig); bis dahin gilt 30 fps (Anzeige „30 fps?“
  neben dem Tempo). Gilt im Videofenster und im Ein-Bildschirm-Modus gleich.
- (Experiment) Reaktionsausgleich: Feld „Ausgleich β“ neben dem Tempo (pro
  Gerät, Standard 0 s). Bei laufendem Video bekommt jede Eingabe die
  Videozeit − Reaktionszeit × Tempo; pausiert keine Korrektur. Ist er aktiv,
  steht „Eingaben −x s“ in der Zeitanzeige.
- Z: Theatermodus (nur Ein-Bildschirm-Modus, siehe dort)
- Tempo und Position immer im Steuerfenster sichtbar.

## Setup-Bildschirm (vor dem Spiel)
- Spielinfo: Datum, Gegner, Heim/Auswärts, Modus GF oder KF.
- (Experiment) „Drittellänge (min)“ (Standard 20, für KF frei einstellbar) und
  „Verlängerung (min)“ (Standard 10). Grundlage der geschätzten Spielzeit
  (siehe „Kennzahlen – Definitionen“). Leeres Feld = Faktor 1 für dieses
  Drittel, mit Hinweis in der Auswertung.
- Kader: Name, Rückennummer, Position. Torwart separat.
- Spielsystem (Formation) einstellbar, getrennt für GF und KF. Die Formation
  bestimmt die Positionen einer Reihe, deren Anordnung auf dem Bildschirm,
  die Tastenbelegung in Durchgang 2 und die Punkte im Passnetzwerk.
  Vorlagen:
  - GF 2-2-1 mit Top (STANDARD): LV, RV (Verteidiger), LF, RF (Flügel/
    Mittelfeld), TOP (vorderster Spieler)
  - GF 2-1-2 (klassisch): LV, RV, C, LS, RS
  - KF 1-2 (STANDARD): D (Defender), LF, RF (zwei Flügel)
  - KF 1-1-1: D, C, S
  Positionsnamen sind im Setup umbenennbar. Datenstruktur generisch halten
  (Formation = Liste von Positionen mit { id, label, x, y, taste }), damit
  weitere Systeme ohne Codeänderung ergänzt werden können.
- Reihen anlegen: Spieler den Positionen der gewählten Formation zuordnen.
  Pro Reihe einen Standard-Bullyspieler festlegen (im 2-2-1 nicht
  zwingend der Top). Zusätzlich Sonderreihen ÜZ, UZ und Spezial mit frei
  wählbarer Spielerzahl und eigener Formation.
- Reihenmodell je Spiel: „Reihen“ (Standard) oder „Blöcke (V/A getrennt)“;
  zusätzlich können Reihe 1–3 6er-Gruppen sein (siehe „Reihenmodelle“).
- Kader und Reihen als Vorlage speichern und für das nächste Spiel laden
  (mit Reihenmodell, Einheiten, 6er-Gruppen und Rotationstabellen).
- (Experiment, `schussort`) „Schussort abfragen“: aus / nur Tore und
  Gegentore / alle eigenen Schüsse (+ Gegentore) / alle Schüsse; „Feld GF
  (bzw. KF) (m)“ Länge × Breite; „Angriff VfB (Kamerasicht)“ je Drittel
  (1, 2, 3, V). Stufe und Feldmaße werden pro Spiel gespeichert und mit
  der Vorlage gespeichert/geladen (Vorlage ohne Angabe: aus bzw. Vorgabe);
  „Neues Spiel“ übernimmt sie wie Kader und Reihen, die Richtung nicht.
  Alte Spiele: aus.

### Spielbericht aus dem Saisonmanager (optional)
- Feld für den Link (…/spiel/<ID>) oder die Spiel-ID aus saisonmanager.de.
- Geprüft (19.10.2026): Ein direkter Abruf aus dem Tagger funktioniert
  NICHT. Die API (`/api/v2/games/<ID>.json`) verlangt einen API-Schlüssel
  („API key required“, auch beim direkten Aufruf im Browser) und sendet
  keine CORS-Freigabe für lokale Dateien. Der Schlüssel der Website wird
  bewusst nicht verwendet. Der Button „Laden“ versucht den Abruf trotzdem
  (falls sich das ändert) und klappt bei Fehler den Ausweichweg auf.
- Ausweichweg mit Anleitung im Tool: Spiel auf saisonmanager.de in Chrome
  öffnen → F12 → Netzwerk → Filter „games“ → F5 → Rechtsklick auf
  „<ID>.json“ → Kopieren → Antwort kopieren → im Tool einfügen und
  „Übernehmen“. Alternativ die Antwort als .json-Datei laden.
- Vor dem Übernehmen ein Dialog: „Unser Team“ (automatisch, wenn genau ein
  Teamname „Ulm“ enthält) und Auswahl der Teile:
  - Spielinfo: Datum, Gegner, Heim/Auswärts.
  - Kader abgleichen per Rückennummer: Namen aktualisieren, neue Spieler
    ergänzen (bestehende Spieler-IDs bleiben, damit Ereignisse gültig
    bleiben); Torhüter erkennen (goalkeeper / Position „Tor“).
  - Tore (Drittel, Zeit, Schütze, Vorlage, Team, Stand) und Strafen
    (Drittel, Zeit, Team, Nummer, Art, Grund) als Referenzliste; Timeouts
    werden mitgespeichert.
  - Startaufstellung als Reihe 1, nur wenn der Bericht eine enthält
    (starting_players); sonst bleiben die Reihen manuell.
- Alles wird im Spiel gespeichert (`game.bericht`, auch in der Sicherung);
  danach braucht das Tool kein Internet mehr, auch nicht nach Neuladen.
- Beim Erfassen eines Tors (J) wird der Schütze (und die Vorlage) des n-ten
  Ulmer Tors laut Bericht vorgeschlagen und im Ereignis gespeichert
  (bearbeitbar).
- Ohne Internet oder bei Fehlern funktioniert die manuelle Eingabe wie
  bisher.

## Durchgang 1 (Spielgerüst, höheres Tempo)
Modus-Umschalter oben: „Durchgang 1“ / „Durchgang 2“.

Tasten in Durchgang 1:
- 1, 2, 3: Reihe 1/2/3 kommt aufs Feld (6er-Gruppe: dieselbe Taste
  ≤ 5 s echte Zeit erneut = nächster Kandidat für „draußen“)
- Blockmodell: 1, 2, 3 = Angriffs-Einheit A1/A2/A3, Q, W, E =
  Verteidigungs-Einheit V1/V2/V3 („Zahlen = Angriff, Buchstaben darunter =
  Verteidigung“). Q, W, E sind in Durchgang 1 sonst nicht belegt (in
  Durchgang 2 sind es Endcodes, dort gelten sie weiter wie bisher).
- 4: ÜZ, 5: UZ, 6: Spezial, 7: ÜZ 2, 8: UZ 2 (zweite Über-/Unterzahlreihe,
  optional: im Setup über „+ zweite ÜZ-/UZ-Reihe“ anlegen; Knopf und Taste
  sind nur aktiv, wenn die Reihe befüllt bzw. schon benutzt ist; auch in
  der Besetzung pro Drittel nur dann sichtbar)
- X: Gegnerschuss (wird automatisch der Reihe auf dem Feld zugeordnet;
  Experiment: danach Ergebnis und ggf. Blocker, siehe unten)
- K: (Experiment) nächster Gegnerschuss ohne Ergebnis (Nachtragen)
- H: Gegentor
- J: Tor Ulm
- B: Bully gewonnen, N: Bully verloren (Bullyspieler = Standard-
  Bullyspieler der aktuellen Reihe, per Klick änderbar)
- P: Strafe oder Penalty (Dialog: Art Strafe/Penalty; Strafe: Team, Spieler,
  Dauer; Penalty siehe unten). Der Hinweis danach nennt die ÜZ-/UZ-Tasten
  (4/5, bei befüllter zweiter Reihe auch 7/8).
- M: (Experiment) Szene markieren – in beiden Durchgängen, ohne Dialog, das
  Video läuft weiter
- L: (Experiment) nächster Schuss ohne Ort (Nachtragen, beide Durchgänge;
  siehe „Schussort“)
- D: Drittelbeginn / Drittelende
- O: Spielunterbrechung Beginn / Ende (siehe „Spielunterbrechungen“;
  wirkt in beiden Durchgängen)

Einzelwechsel: Rechtsklick auf einen Spielerbutton öffnet eine Bankliste,
der gewählte Spieler ersetzt ihn ab der aktuellen Videozeit.

Bei Tor und Gegentor wird automatisch gespeichert, welche Spieler laut
aktuellem Stand auf dem Feld stehen (für Plus/Minus). Der Stand wird im
Ereignis angezeigt und ist bearbeitbar.

### Penaltys (Strafschüsse)
Ablauf im Spiel: Pfiff → Uhr steht → Penalty → bei Tor Anspiel in der
Mitte, sonst Bully aus der Ecke → erst dann läuft die Uhr weiter.
- Erfassung über P, Art „Penalty“. Felder: Penalty für (VfB / Gegner),
  Schütze (VfB: Kader, Gegner: Rückennummer), Torwart (bei Gegner-Penalty
  unser Torwart auf dem Feld, vorbelegt; bei VfB-Penalty optional die
  Nummer des Gegner-Torwarts), Ergebnis Tor / gehalten / vorbei (inkl.
  Pfosten/Latte).
- In einem Schritt (ein Strg+Z) entstehen: Unterbrechung mit Grund
  „Penalty“ (Banner „PENALTY“, zählt nicht als Eiszeit), das Ereignis
  `penalty` und bei Tor ein Tor bzw. Gegentor mit `penalty: true` und
  `penaltyId`. Die Unterbrechung endet automatisch beim nächsten Bully
  (B/N, im selben Rückgängig-Schritt wie das Bully) oder manuell mit O.
- Bearbeiten des Penaltys (Ereignisliste) legt das zugehörige Tor an, passt
  es an oder entfernt es; Löschen des Penaltys löscht das zugehörige Tor mit.
- Durchgang 2: Wird während einer Penalty-Unterbrechung eine Kette
  begonnen, erscheint ein Hinweis (die Uhr steht).
- Eigener Ereignistyp statt Unterart von `strafe`: andere Felder (Schütze,
  Torwart, Ergebnis statt Dauer), keine Zeitstrafe; Strafen zählen bei
  Über-/Unterzahl als Anzahl, ein Penalty darf dort nie mitzählen.
- Auswertung: Penalty-Tore zählen für den Spielstand, den Bericht-Abgleich
  und die Übersicht „Penaltys“ (Anzahl, Tore für/gegen, Schütze, Torwart).
  Sie zählen – wie im Eishockey üblich – nicht für Plus/Minus, nicht für
  Corsi/Fenwick, nicht als Schuss/Gegnerschuss und nicht als Tor/Gegentor
  der Reihe auf dem Feld (deshalb fehlen sie auch in der Gesamtzeile des
  Reihenvergleichs), nicht bei Konter, Fangquote und Ergebnis der
  Gegnerschüsse und färben keine Schicht. Der Check „Tore Durchgang 1 vs.
  Schüsse mit Ergebnis Tor in Durchgang 2“ nimmt sie aus. Die
  Schuss-Spalten der Spielertabelle (aus Durchgang 2) enthalten keine
  Penaltys; Penalty-Tore stehen beim Schützen in der Übersicht „Penaltys“.
- Saisonmanager: Tore, deren Tor-Art „Penalty“ bzw. „Strafstoß“ enthält,
  sind in der Referenzliste als „Tor (Penalty)“ gekennzeichnet; im Abgleich
  steht „laut Bericht Penalty“. Die genaue Bezeichnung im Saisonmanager ist
  noch nicht an einem echten Bericht geprüft.
- Excel: Penaltys im Ereignis-Blatt; im Blatt „Gesamt“ unter den Shifts
  eine Tabelle „Penaltys“ (nur wenn es welche gibt).

### Markierungen (Experiment, `markierungen`)
- Taste M (beide Durchgänge) oder Knopf „Markieren β“ setzt sofort eine
  Markierung `{ typ: 'markierung', time }` zur aktuellen Videozeit, ohne
  Dialog; das Video läuft weiter.
- In der Ereignisliste bearbeitbar: Kategorie (Lehrszene, Social Media,
  Tor/Chance, Sonstiges), Notiz, Vorlauf/Nachlauf (Standard 8 s / 4 s);
  eigener Filter „Markierungen“, Löschen und Strg+Z wie bei allen Ereignissen.
- Auswertung → Szenen: Auswahl „Markierte Szenen“ (alle, je Kategorie oder
  ohne Kategorie) öffnet die Playlist; Abspielen, CSV und ffmpeg-Export wie
  bei den übrigen Szenen.
- Markierungen zählen in keiner Statistik. Im Standardmodus bleiben sie
  gespeichert, werden aber weder in der Liste noch im Excel gezeigt, und M
  wirkt dort nicht.

### Schussort (Experiment, `schussort`)
**Feldskizze.** Draufsicht des Spielfelds in Kamerasicht: lange Seite
waagerecht, die Seite nahe der Kamera unten; Bande mit runden Ecken,
Mittellinie, Torräume, Schutzräume, Tore (Öffnung zur Mitte) und
Bullypunkte (Kreuze). Maße als Konstanten `FELD` (Regeln Floorball
Deutschland/IFF):

| | GF | KF |
|---|---|---|
| Spielfeld (Vorgabe, pro Spiel änderbar) | 40 × 20 m | 28 × 16 m |
| Torraum | 4 × 5 m, 2,85 m von der Querbande | 3 × 4,5 m, 2,35 m |
| Torlinie (Pfosten) | 3,5 m von der Querbande | 3,0 m |
| Schutzraum | 1 × 2,5 m vor der Torlinie | 1 × 2,5 m |
| Tor | 1,60 m breit, 0,65 m tief | 1,60 m |
| Bullypunkte | Mitte; Mittellinie und verlängerte Torlinien je 1,5 m von der langen Bande | ebenso |

Die Skizze erscheint in der Erfassung oben in der Steuerspalte (anstelle
der Feldanzeige), also auch im Ein-Bildschirm-Modus neben dem Video
(1366 × 768: ca. 410 × 220 px; Zwei-Bildschirme: bis 640 px breit).

**Angriffsrichtung.** `game.richtung = { '1': 'rechts' | 'links', '2', '3',
'V' }` = Richtung, in die Ulm angreift, so wie die Kamera es zeigt. Abfrage
beim Drittelbeginn (D) im Besetzungsdialog („Angriff VfB“, ← → wählt,
Vorschlag: gewechselt gegenüber dem vorigen Drittel); änderbar im Setup,
am Drittel-Ereignis (✎) und in der Skizze selbst. Die Richtung ist kein
Ereignis (Strg+Z wirkt nicht darauf).

**Abfrage.** Je nach Stufe im Setup:
- eigene Schüsse: in Durchgang 2 nach E und dem Ergebnis (Stufe „nur
  Tore“: nur bei Tor);
- Gegnerschüsse: in Durchgang 1 nach X und dem Ergebnis bzw. nach dem
  Blocker (Enter = Ergebnis unbekannt: nur Stufe „alle“); beim Nachtragen
  der Ergebnisse (K) keine Skizze;
- Gegentor H: immer ab Stufe „nur Tore“; gibt es einen Gegnerschuss ±3 s,
  gehört der Ort zu diesem;
- Tor Ulm J: kein Ort – er kommt aus der Kette in Durchgang 2; Tore ohne
  Kette über die Ereignisliste nachtragbar. Penalty-Tore haben keinen Ort.
- Die Skizze springt auf die Schusszeit (Standbild), nach dem Klick zurück
  an die alte Stelle im alten Zustand (läuft/Pause, Tempo). Esc bzw.
  Rücktaste = Ort unbekannt. Ziffern, Buchstaben, Leertaste und Tempo
  wirken nicht, solange die Skizze offen ist; ← → und der Frame-Schritt
  spulen; Strg+Z schließt die Skizze und macht die letzte Eingabe
  rückgängig. Klicks auf Erfassungsknöpfe sind gesperrt.
- Rückmeldung unter der Kopfzeile: Mini-Skizze und Text, z. B. „Slot, 6 m“
  (ohne Richtung: „Richtung fehlt“).
- Ereignisliste: Knopf ◌ (ohne Ort) bzw. ⌖ (mit Ort, Tooltip mit Zone und
  Distanz) an jedem Schussversuch öffnet die Skizze mit dem bisherigen
  Punkt; dort auch „Ort entfernen“. Jede Änderung ist ein Schritt für Strg+Z.

**Nachtragen.** Taste L oder Knopf „Nächster Schuss ohne Ort β“ (Filter
alle / eigene / Gegner, Anzeige „noch x von y offen“): springt 3 s vor den
nächsten Schuss ohne Ort, spielt bis zum Schuss, öffnet die Skizze und
geht nach dem Klick zum nächsten. Enter überspringt, Esc beendet.

**Daten.** Gespeichert wird nur der rohe Klick in Kamerasicht, 0–100
(x links → rechts, y oben → unten): eigener Schuss `ballbesitz.ort`,
Gegnerschuss/Gegentor/Tor ohne Kette `ort`. Lage, Distanz, Winkel und Zone
werden erst in der Auswertung berechnet (siehe Kennzahlen, Abschnitt 16);
eine korrigierte Richtung wirkt deshalb sofort auf alle Karten.

**Plausibilitätschecks.** Schüsse ohne Ort (je eigene/Gegner, Sprung zum
ersten); Schüsse mit Ort, aber ohne Richtung; Schuss aus der eigenen
Hälfte des Schützen → „Angriffsrichtung prüfen?“; ab 2 solchen Schüssen in
einem Drittel, die mehr als die Hälfte der Schüsse mit Ort sind →
„Angriffsrichtung vermutlich vertauscht“.

### Ergebnis von Gegnerschüssen (Experiment)
Schalter `gegnerschussErgebnis`. Im Standardmodus verhält sich X wie
bisher (keine Auswahl), alle Zahlen bleiben gleich.
- X legt den Gegnerschuss sofort an (Videozeit, Reihe). Danach erscheint in
  der Erfassung (und im Video-Overlay) die Ergebnisauswahl; das Video läuft
  weiter, wie bei der Schussauswahl in Durchgang 2:
  - 2 = gehalten (aufs Tor, Torwart hält; auch ein abgefälschter Schuss,
    der trotzdem aufs Tor kommt)
  - 3 = geblockt (von einem Ulmer Feldspieler aufgehalten, bevor er das Tor
    erreicht)
  - 4 = vorbei (inkl. Pfosten/Latte)
  - 1 = Tor: der eben angelegte Gegnerschuss wird zum Gegentor (wie H, mit
    den Spielern auf dem Feld für Plus/Minus) – kein zweites Ereignis
  - Esc oder Enter = unbekannt (Schuss bleibt ohne Ergebnis)
- Nach 3 folgt die Blocker-Auswahl: Positionstasten der Formation der Reihe
  auf dem Feld (wie in Durchgang 2, z. B. GF 2-2-1: 1 LV, 2 RV, 3 LF, 4 RF,
  5 TOP), Buttons anklickbar, 0 = anderer Spieler (Kader-Dialog, hält das
  Video kurz an), Esc/Enter = Blocker unbekannt. Der Torwart ist kein Blocker.
- Solange die Auswahl offen ist, wirken Ziffern nur dort (keine
  Reihenwechsel; andere Ziffern werden ignoriert). Ein Buchstabe (X, H, B,
  D, O …) schließt die Auswahl (Ergebnis unbekannt) und wirkt dann normal.
- Letzte Aktion z. B. „Gegnerschuss – gegen Reihe 2 · geblockt · #7 Müller“.
- Ergebnis und Blocker sind in der Ereignisliste bearbeitbar (dort auch
  „Tor – wird zum Gegentor“); Strg+Z nimmt Ergebnis, Blocker und die
  Umwandlung zum Gegentor jeweils einzeln zurück.
- Nachtragen: Knopf „Nächster Gegnerschuss ohne Ergebnis“ und Taste K
  (in keinem Modus anders belegt) springen 3 s vor den nächsten offenen
  Gegnerschuss ab der aktuellen Videozeit (am Ende wieder von vorn),
  spielen ab und öffnen die Auswahl; danach geht es automatisch weiter.
  Enter = unbekannt lassen und weiter, Esc = Nachtragen beenden. Anzeige
  „noch x von y offen“.
- Ein Gegnerschuss mit Gegentor ±3 s (X und H zur selben Szene, wie in
  älteren Spielen) gilt als Tor: nicht „offen“, wird beim Nachtragen
  übersprungen.

### Reihenmodelle: 6er-Gruppen und Blöcke (Zusatz zu Update C)
Gemeinsames Konzept ist die **Einheit**: eine Gruppe von Spielern, die
gemeinsam wechselt, mit festen Positionen und Mitgliedern. Eine klassische
Reihe ist eine Einheit mit so vielen Mitgliedern wie Positionen; eine
6er-Gruppe ist eine Einheit mit einem Mitglied mehr; im Blockmodell stehen
immer zwei Einheiten gleichzeitig auf dem Feld (Verteidigung + Angriff).
Ein Wechsel speichert in jedem Modell weiter die tatsächlich auf dem Feld
stehenden Spieler (`spieler[]`); alle Auswertungen funktionieren deshalb
unverändert, die neuen Felder sind optional.

**6er-Gruppen (Reihe 1–3, Standard).** Im Setup und in der Besetzung pro
Drittel hat Reihe 1–3 eine Zeile „6.“ (Springer). Ist sie besetzt, gibt es
unter den Reihen eine Rotationstabelle „wenn X draußen → Besetzung“. Die
Vorbelegung: Der Springer übernimmt die Position dessen, der draußen sitzt.
Jede Zeile ist per Auswahlliste änderbar (Tausch zweier Spieler;
geänderte Zeilen sind mit ✎ markiert, „Vorbelegung wiederherstellen“
setzt zurück). Höchstens ein Mitglied mehr als Positionen.
- Erfassung (D1): Taste 1–3 wie bisher. Das Tool schlägt vor, wer draußen
  sitzt: wer am längsten nicht draußen war, bei Gleichstand nach der
  Reihenfolge der Gruppe. Stimmt der Vorschlag, ist kein Zusatzdruck nötig.
  Sonst: dieselbe Taste innerhalb von `KZ.ROTATION_KORREKTUR_S` = 5 s
  echter Zeit (Uhrzeit, nicht Videozeit – bei 4× wären 5 s Video nur gut
  1 s) erneut = nächster Kandidat, oder Klick in der Leiste
  „Reihe 1 – draußen: …“. Das Video hält nicht an; es entsteht kein
  zusätzliches Ereignis. Overlay und Kopfzeile zeigen „Reihe 1 (ohne #10)“.
- Korrektur: in der Ereignisliste (Feld „Draußen (Rotation)“), per
  Einzelwechsel, und aus Durchgang 2: Wählt man mit 0 einen Spieler, der laut
  Tool draußen sitzt, aber zur Gruppe gehört, bietet die Leiste
  „Rotation korrigieren“ an, wer stattdessen draußen saß.
- Einsätze: Wer in einer Schicht draußen sitzt, hat in ihr keinen Einsatz.
- Auswertung (Experiment, `reihenmodelle`): Tabelle „6er-Gruppen:
  Besetzungen“ – eine Zeile je Spieler, der draußen saß (Eiszeit, Einsätze,
  CF, CA, CF %, Tore, Gegentore, Pass %; Schüsse/Tore zur Besetzung zu ihrer
  Zeit, Pässe zur Besetzung bei Kettenbeginn); Spalte „Pausen in der
  Rotation“ in der Spielertabelle.

**Blöcke (Standard).** Reihenmodell „Blöcke (V/A getrennt)“ im Setup, nur
änderbar, solange es noch keine Wechsel gibt. Verteidigungs-Einheiten
V1–V3 (Großfeld: LV/RV-Duo, Kleinfeld: D) und Angriffs-Einheiten A1–A3
(Großfeld: Trio, Kleinfeld: Duo); die Positionen kommen aus der Formation
(Verteidigung = LV, RV, D; alle übrigen = Angriff). Je Einheit ein
optionaler Name („V1 Müller/Maier“). ÜZ, UZ und Spezial bleiben komplette
Reihen. Vorlage und Besetzung pro Drittel kennen die Einheiten.
- Erfassung (D1): Eine Taste wechselt nur ihre Einheit. Zwei Tasten
  ≤ `KZ.BLOCK_WECHSEL_S` = 1 s (Videozeit) auseinander = ein Wechsel. Nach
  ÜZ/UZ oder Drittelbeginn mit nur einer Taste wird für die andere Art die
  zuletzt eingesetzte Einheit übernommen (Hinweis in der Leiste); gibt es
  noch keine, die erste. Overlay „V2 + A3“.
- Ereignis: `wechsel` mit `reihe: 'B'`, allen 5 Spielern in `spieler[]`,
  `einheiten: { v, a }` und `gewechselt: ['v' | 'a', …]`.
- Einsätze pro Einheit (siehe „Auswertung“, Einsätze).
- Auswertung: Die Rechnung „je Reihe“ läuft zweimal – aus Sicht der
  Verteidigung (die V-Einheit gilt als Reihe auf dem Feld) und des
  Angriffs. Spielerwerte hängen davon nicht ab. Reihenvergleich (Standard)
  mit Zeilen V1, V2, …, A1, A2, …: „Gesamt“ = V-Einheiten + Sonderreihen
  (die A-Zeilen zeigen dieselbe Zeit aus der zweiten Sicht und zählen nicht
  doppelt). Experiment: Kombinationsmatrix V × A (Zeit, CF % mit Schüssen
  für:gegen, Tore:Gegentore, Plus/Minus; Klick spielt die Szenen),
  Corsi/Fenwick je Einheit (in den bestehenden Tabellen), Passmatrix,
  Passnetzwerk und Schusskarte filterbar nach Einheit.

### Reihenbesetzung pro Drittel
Oft fehlt ein Spieler und jemand hilft in einer zweiten Reihe aus, pro
Drittel ein anderer. Deshalb:
- Beim Erfassen von „Drittelbeginn“ (Taste D) erscheint der Dialog
  „Besetzung für dieses Drittel“ mit allen Reihen, vorausgefüllt mit der
  Besetzung des vorherigen Drittels (beim 1. Drittel: Setup), per Klick
  änderbar. Enter übernimmt. Abbrechen erfasst den Drittelbeginn nicht.
- Die Besetzung wird als eigenes Ereignis `aufstellung` mit Zeitstempel
  gespeichert (zusammen mit dem Drittelbeginn ein Schritt für Strg+Z).
  Das Setup bleibt unverändert und gilt nur, solange es noch keine
  Besetzung gibt.
- Reihenwechsel (Tasten 1–6) übernehmen immer die Besetzung, die zur
  Videozeit des Wechsels gilt, auch beim nachträglichen Erfassen in einem
  früheren Drittel. Eine neue Besetzung gilt ab Drittelbeginn auch für die
  Reihe, die gerade auf dem Feld steht.
- Wird eine Besetzung nachträglich geändert (Ereignisliste, ✎), bietet das
  Tool an, die Wechselereignisse dieses Drittels anzupassen. Einzelwechsel
  bleiben erhalten.
- „Auch in Reihe übernehmen“ beim Einzelwechsel ändert die Besetzung des
  laufenden Drittels (ohne Besetzung: das Setup).

## Durchgang 2 (Ballbesitzketten, normales Tempo)
Das Tool ermittelt aus den Wechseln von Durchgang 1, welche Spieler zur
aktuellen Videozeit auf dem Feld stehen, und zeigt automatisch deren
Buttons. Das funktioniert auch beim Zurückspulen.

Bildschirm: Spielerbuttons so angeordnet wie die gewählte Formation auf
dem Feld (Spielrichtung nach oben, Torwart unten mittig). Beispiel 2-2-1:
TOP oben mittig, LF/RF in der Mitte links/rechts, LV/RV unten links/rechts.
Darunter die laufende Kette als Text, z. B.
„Ballgewinn → Chris → Ole → Chris → Franzi“.

Tasten in Durchgang 2:
- Spieler nach Position (fest, unabhängig vom Namen), Belegung kommt aus
  der Formation:
  GF 2-2-1: 1 = LV, 2 = RV, 3 = LF, 4 = RF, 5 = TOP, 6 = Torwart
  GF 2-1-2: 1 = LV, 2 = RV, 3 = C, 4 = LS, 5 = RS, 6 = Torwart
  KF 1-2:   1 = D, 2 = LF, 3 = RF, 6 = Torwart
  KF 1-1-1: 1 = D, 2 = C, 3 = S, 6 = Torwart
  Die zugehörige Taste steht klein auf jedem Spielerbutton.
- Start eines Ballbesitzes:
  A = Ballgewinn, S = Bully, D = Freischlag, F = Torwart, G = loser Ball
- Ende eines Ballbesitzes:
  Q = Fehlpass, W = Ballverlust (Zweikampf/Dribbling), E = Schuss,
  R = weggeschlagen, T = Unterbrechung
- Nach E öffnet sich die Schussauswahl: 1 = Tor, 2 = gehalten,
  3 = geblockt, 4 = vorbei
- 0: „Anderer Spieler“ (Auswahl aus dem ganzen Kader, falls jemand
  angespielt wird, der laut Tool nicht auf dem Feld ist)
- Esc: laufende Kette verwerfen

Regeln:
- Jeder Spielerklick hängt den Spieler an die Kette an und speichert die
  Videozeit. Derselbe Spieler zweimal hintereinander wird ignoriert.
- Startcode-Vorauswahl, wenn vor dem ersten Spieler kein Start gedrückt
  wurde: nach einem Bully-Ereignis aus Durchgang 1 in den letzten 3 s →
  Bully; nach einem Gegnerschuss (letzte 5 s) → Torwart; sonst →
  „unbekannt“. Die Vorauswahl ist hervorgehoben und jederzeit per
  Starttaste änderbar. Gespeichert wird `startVorauswahl = true`.
- Ballgewinn wird nie vorausgewählt, sondern nur per Taste A erfasst.
  Eine Kette mit Start „unbekannt“ zählt nicht als Ballgewinn.
- Ein Endcode schließt den Ballbesitz ab und speichert ihn.
- Ballgewinn-Definition: siehe „Entscheidungen“ (Hilfetext im Tool).

## Spielunterbrechungen (Timeouts, lange Unterbrechungen)
- Taste O startet eine Spielunterbrechung, nochmal O beendet sie. Die
  Taste wirkt in beiden Durchgängen (auch als Button „Unterbrechung“).
- Beim Start fragt ein kleiner Dialog die Art ab: Timeout VfB, Timeout
  Gegner, Verletzung, Sonstiges, Penalty (Enter = Timeout VfB; „Penalty“
  entsteht normalerweise automatisch mit einem Penalty und endet beim
  nächsten Bully, siehe „Penaltys“). Das Video pausiert
  währenddessen.
- Gespeichert als Ereignis `unterbrechung` mit art = beginn | ende und
  grund. Erscheint in der Ereignisliste (Filter „Unterbrechungen“) und im
  Excel-Blatt „Ereignisse“.
- Die Zeit zwischen Beginn und Ende zählt nicht als Eiszeit, nicht als
  Einsatzdauer und nicht in die Pro-10-Minuten-Werte. Eine Unterbrechung
  teilt einen Einsatz nicht: Bleibt dieselbe Reihe danach auf dem Feld,
  läuft der Einsatz weiter; ein Reihenwechsel während der Unterbrechung
  startet wie immer neue Einsätze (siehe „Einsätze“ in der Auswertung).
- Eine laufende Unterbrechung ist im Videofenster-Overlay (roter Balken,
  z. B. „⏸ TIMEOUT VfB“) und im Steuerfenster (rotes Badge mit Dauer)
  deutlich sichtbar.
- Nicht zu verwechseln mit dem Endcode T („Unterbrechung“) einer
  Ballbesitzkette in Durchgang 2.

## Korrektur und Sicherheit
- Strg+Z: Rückgängig, beliebig oft (auch Wechsel und Kettenschritte).
- Ereignisliste am rechten Rand, neueste oben, filterbar nach Typ.
  Klick auf eine Zeile springt im Video 3 s vor das Ereignis.
  Jede Zeile bearbeitbar und löschbar.
- Automatisches Speichern nach jeder Eingabe (localStorage oder IndexedDB).
- Button „Sicherung exportieren“ (JSON) und „Sicherung laden“.

## Auswertung (eigener Tab)
Oben ein Umschalter: Gesamt · 1. Drittel · 2. Drittel · 3. Drittel (plus
Verlängerung, falls erfasst). Alle Tabellen, die Passmatrix und das
Passnetzwerk richten sich danach; die Plausibilitätschecks gelten immer
für das ganze Spiel. Zuordnung zum Drittel über die Videozeit zwischen
Drittelbeginn und Drittelende; eine Kette zählt zu dem Drittel, in dem sie
beginnt; die Eiszeit wird am Drittelende abgeschnitten.

**Situationsfilter (Experiment, `situationsfilter`).** Daneben
„Situation: Alle | 5 gegen 5 (KF: gleiche Stärke) | Überzahl | Unterzahl“.
Wird nicht gemerkt (nach dem Neuladen „Alle“); mit „Alle“ sind alle Zahlen
wie bisher. Der Filter wirkt auf alles, genau wie die Drittel-Auswahl:
- Situation = Situation der Reihe auf dem Feld (`sitOf`; ohne Reihe =
  gleiche Stärke; Blockmodell = gleiche Stärke). Spezial und Penaltys sind
  keine gleiche Stärke; Penaltys gehören zu keiner Situation.
- Zeit (Eiszeit, Spielzeit, Einsätze, /10) nur, solange eine Reihe dieser
  Situation auf dem Feld steht; Ereignisse zählen zu ihrer Zeit, Ketten bei
  Kettenbeginn; Plus/Minus nur für Tore in dieser Situation. Die Anzahl
  der Strafen (Über-/Unterzahl-Tabelle) bleibt ungefiltert.
- CF, CA, CF %, „Gegner aufs Tor (Feld)“ und „FA (Feld)“ je Spieler rechnen
  bei „Alle“ wie bisher 5 gegen 5, unter dem Filter „Überzahl“/„Unterzahl“
  in dieser Situation (Spaltenkopf z. B. „CF (ÜZ)“, Tooltip nennt die
  Situation; ebenso Duos). CF % rel. zeigt unter ÜZ/UZ „–“ (Tooltip: nur
  bei gleicher Stärke sinnvoll).
- Der Filtername steht in jeder Überschrift („Spieler – Gesamt · Überzahl“).
- Summenprobe: gleich + ÜZ + UZ + Spezial = Alle für alle Spieler- und
  Reihenwerte. Ausnahme: Einsätze des Torwarts (sein durchgehender Einsatz
  zählt in jeder Situation, in der er auf dem Feld war).
- Plausibilitätscheck „Strafe aktiv, aber keine ÜZ/UZ-Reihe auf dem
  Feld?“ (nur Hinweis, nichts wird umgedeutet): nach einer Strafe von 2,
  2+2, 5 min oder Matchstrafe in den ersten `KZ.STRAFE_PRUEF_S` = 120 s
  geschätzter Spielzeit (Netto-Video × Faktor des Drittels), ab
  `KZ.STRAFE_TOLERANZ_S` = 10 s Video nach der Strafe, ohne Stillstände;
  endet am Drittelende und bei 2- bzw. 2+2-min-Strafen mit dem
  Überzahltor. Kein Hinweis bei 10-min-Strafen und wenn beide Teams
  gleichzeitig bestraft sind (Prüffenster überschneiden sich). Mit
  Sprunglink zur ersten Stelle.

1. Spielertabelle im Stil der bisherigen Excel-Statistik:
   Reihe (Besetzung im gewählten Drittel; bei „Gesamt“ alle Reihen des
   Spielers, z. B. „R2 / R3“, ergänzt um tatsächliche Einsätze laut Wechseln),
   Eiszeit gesamt und pro Einsatz, Ballgewinne, Schüsse (Tor, gehalten,
   geblockt, vorbei, gesamt), Bullys (gewonnen, verloren, Quote),
   Pässe (erfolgreich, Fehlpass, Quote), Ballverluste, Plus/Minus.
   Eiszeit = Videozeit auf dem Feld ohne O-Unterbrechungen.
   (Experiment) dazu Spielzeit (geschätzt), CF, CA, CF %, CF % relativ,
   Ballbesitzanteil, Konter verursacht (Definitionen siehe „Kennzahlen –
   Definitionen“); „Eiszeit (Video)“ = ohne Stillstände (O-Unterbrechungen
   und Tor-Pausen).
   Erfolgreicher Pass = zwei aufeinanderfolgende Spieler in einer Kette.
   Fehlpass = letzter Spieler einer Kette mit Ende Q.
   Ballgewinn = erster Spieler einer Kette mit Start = Ballgewinn und
   startVorauswahl = false (Taste A gedrückt bzw. im Ereignis bestätigt).
   Einsätze = Reihen-Einsätze (nicht die zusammenhängende Zeit auf dem
   Feld), Tooltip: „Jeder Reihen-Einsatz zählt einzeln, auch ohne Verlassen
   des Feldes.“ Regeln:
   - Jeder Reihenwechsel (1–6) startet für alle Feldspieler der neuen Reihe
     einen neuen Einsatz, auch für Spieler, die schon auf dem Feld standen
     (Aushelfer von Reihe 1 direkt in Reihe 2 = 2 Einsätze; Wechsel in
     ÜZ/UZ und zurück zählen jeweils neu).
   - Doppeldruck derselben Reihe, während sie auf dem Feld steht: kein neuer
     Einsatz (nur für Spieler, die dabei neu dazukommen).
   - 6er-Gruppe: Wer in einer Schicht draußen sitzt, hat in ihr keinen
     Einsatz.
   - Blockmodell (Einsatz pro Einheit): Ein Wechsel gibt nur den Spielern
     der gewechselten Einheit(en) einen neuen Einsatz (dieselbe Einheit
     nochmal = Doppeldruck) sowie jedem, der neu aufs Feld kommt. Wer in der
     anderen Einheit auf dem Feld bleibt, behält seinen Einsatz: Wechselt
     der Angriff dreimal und die Verteidigung einmal, haben die Verteidiger
     2 Einsätze, nicht 4. Schichten (Schichtliste, Schichtverlauf) werden je
     Einheit gezählt.
   - Einzelwechsel: nur der eingewechselte Spieler beginnt einen neuen
     Einsatz, die anderen laufen weiter.
   - Unterbrechungen (O) und die Zeit zwischen Tor und Anspiel teilen einen
     Einsatz nicht.
   - Drittelbeginn startet immer neue Einsätze.
   - Torhüter: neue Einsätze nur bei Torwartwechsel bzw. Drittelbeginn.
   - Ø Einsatz = Eiszeit / Einsätze. Gilt für alle Ansichten (Gesamt, pro
     Drittel) und den Excel-Export; berechnet rückwirkend aus den
     Ereignissen.
2. Passmatrix als Heatmap (Zeilen = Passgeber, Spalten = Empfänger),
   nach Reihen sortiert, Filter nach Reihe (Blockmodell: nach Einheit).
3. Passnetzwerk pro Reihe als SVG: Spieler als Punkte an ihrer
   Position laut Formation (x/y aus der Formation), Linienstärke = Passanzahl (beide Richtungen getrennt oder
   zusammengefasst umschaltbar), Punktgröße = Ballkontakte.
4. Reihenvergleich: Eiszeit, eigene Schüsse, zugelassene Gegnerschüsse
   (inkl. Gegentore ohne erfassten Gegnerschuss ±3 s), Tore, Gegentore,
   jeweils absolut und pro 10 Minuten Eiszeit. (Experiment) Spielzeit
   (geschätzt) und „/10“ auf geschätzte Spielzeit; dazu CF %,
   Ballbesitzanteil, längste Phase, Konter gegen uns, Gegenpressing-Erfolg,
   CA/10 je Schichtphase.
5. Plausibilitätschecks mit Warnhinweisen: Anzahl Tore aus Durchgang 1
   vs. Schüsse mit Ergebnis Tor aus Durchgang 2; Zeitabschnitte ohne Reihe
   auf dem Feld; nicht abgeschlossene Ketten; mit Spielbericht: Anzahl und
   Reihenfolge (Team, Drittel) der Tore und Strafen laut Bericht gegen die
   in Durchgang 1 erfassten, Schützen der Ulmer Tore; Unterbrechung ohne Ende;
   Unterbrechung über eine Drittelgrenze hinweg; Ballbesitzketten während
   einer Unterbrechung; Tor ohne Bully in den folgenden 3 min;
   (Experiment) Ketten mit mehr als 8 s zwischen zwei Kontakten;
   (Experiment) Gegnerschüsse ohne Ergebnis (Anzahl, Sprung zum ersten),
   geblockt ohne Blocker, Blocker laut Wechseln nicht auf dem Feld.
6. (Experiment) Unterreiter „Übersicht | Erweiterte Kennzahlen“. Die Erweiterten
   Kennzahlen zeigen die Blöcke Grundlagen (Faktoren je Drittel, Hinweis
   zur Schätzung), Corsi (Situation umschaltbar), Ballbesitzzeit (mit
   Prüfliste „> 8 s zwischen zwei Kontakten“, klickbar), Umschalten,
   Schichtverlauf (Tabelle + kleines Balkendiagramm), Bully-Wert,
   Spielstand, Duos (filterbar nach Spieler), Über- und Unterzahl, Rollen im
   Passnetzwerk. Der Drittel-Umschalter gilt auch hier. Im Passnetzwerk
   Punktgröße umschaltbar: Ballkontakte | beteiligt an %.
7. (Experiment) Clip-Playlist: jede Zahl ist anklickbar (Definition der Belege siehe
   „Kennzahlen – Definitionen“, Abschnitt 10) und öffnet unten rechts eine
   Playlist; Schnellauswahl „▶ Alle Tore“, „▶ Alle Gegentore“, „Alle
   Schüsse von …“.
8. (Experiment) Ergebnis von Gegnerschüssen: Spielertabelle zusätzlich
   Blocks, Blocks/10, Gegner aufs Tor (Feld) und FA (Feld); darunter die
   Tabellen „Gegnerschüsse nach Reihe β“ (Gegnerschüsse, aufs Tor,
   geblockt, vorbei, unbekannt, aufs Tor/geblockt/vorbei je 10 min, Anteil
   aufs Tor, Blockquote, FF, FA, FF %) und „Torhüter β“ (Paraden,
   Gegentore, Fangquote). Definitionen siehe „Kennzahlen – Definitionen“,
   Abschnitt 13.
9. Penaltys (Standard): Übersicht „Penaltys“ unter dem Reihenvergleich,
   nur wenn es im Zeitraum Penaltys gibt (Anzahl, Tore für/gegen, je
   Penalty Zeit, Team, Schütze, Torwart, Ergebnis).
10. (Experiment) Lose Bälle und Rückeroberungen in Spielertabelle und
    Reihenvergleich; Tabelle „Ballsicherheit β“ (Abschnitte 14 und 15 der
    Kennzahlen-Definitionen).
11. (Experiment) Schnellauswahl „Markierte Szenen“ (siehe „Markierungen“).
12. (Experiment, `schussort`) Unterreiter „Schusskarte β“: zwei Halbfelder
    im gleichen Maßstab, links „Unsere Schüsse“ (aufs gegnerische Tor),
    rechts „Gegnerschüsse“ (aufs eigene Tor), Tor oben, aus Sicht des
    Schützen; Zonengrenzen gestrichelt. Filter: Drittel (oben), Reihe (wie
    im Reihenvergleich), Spieler (eigene: Schütze; Gegner: auf dem Feld inkl.
    Torwart), Situation, Ergebnis. Symbole: Tor = gefüllter Stern, gehalten
    = Kreis, geblockt = Dreieck, vorbei = Kreuz, unbekannt = Raute, dazu
    Farbe. Klick auf einen Punkt spielt die Szene, ein aufgezogener Rahmen
    alle markierten als Playlist. Darunter „Schüsse je Zone β“ (eigene und
    Gegner: Anzahl, Anteil, aufs Tor, Tore; Summe = alle Schüsse mit Ort).
    Reihenvergleich: Slot-Anteil eigene/Gegner, Ø Distanz eigene/Gegner;
    Spielertabelle: Schüsse aus dem Slot, Ø Schussdistanz (je mit n).
13. (Experiment, `schussartAuto`) Tabelle „Schussarten β“ in der Schusskarte
    (gefiltert wie die Karte, auch ohne Ort).
14. (Experiment, `paradenAuto`) Tabelle „Paradenarten β“ in der Schusskarte
    und Spalten je Paradenart in der Tabelle „Torhüter β“.

## Grafiken, Steckbrief, Saison und Highlights (Update C, Experiment)
Grundregeln: keine neue Eingabe, alles aus vorhandenen Daten. Jede Grafik
hat einen eigenen Schalter (siehe Modus-Tabelle); im Standardmodus gibt
es keine neuen Reiter, Blätter oder Grafiken. Fehlen Daten, steht „nicht
erfasst“ statt 0. Bildschirm und Excel nutzen dieselbe Zeichenschicht
(Canvas; Excel als PNG in doppelter Auflösung, heller Druckstil). Farben:
VfB blau und durchgezogen, Gegner orange und gestrichelt – nie nur über
die Farbe unterschieden. Klick auf eine Fläche spielt die Szenen
(Playlist). Filter: Drittel, Reihe/Einheit und der zentrale
Situationsfilter (keine eigenen Situationsfilter in den Grafiken).
„Reihe“ meint überall Reihe bzw. Einheit (Blockmodell).

### Spielverlauf (`spielverlauf`)
- Kumulierte Schussversuche (wie Corsi: eigene Schüsse aus Durchgang 2
  bzw. Tore aus Durchgang 1, Gegnerschüsse und Gegentore ohne Dublette;
  ohne Penaltys) über die Zeit. Endstand = CF/CA gesamt (HD-MA 42 : 46).
- Tore als Punkt mit Spielstand, Penalty-Tore als Raute; Hintergrund
  Überzahl/Unterzahl, Unterbrechungen schraffiert; Band unten: Reihe auf
  dem Feld (Blockmodell: zwei Bänder V und A; 6er-Gruppe im Tooltip
  „Reihe 1 ohne #X“).
- Zeitachse: Videozeit oder geschätzte Spielzeit (Drittelfaktor, ohne
  Unterbrechungen). Optional Ballbesitzanteil gleitend
  (`KZ.BB_FENSTER_S` = 180 s, nur mit Durchgang 2).
- Situationsfilter: nur Schüsse dieser Situation zählen, die übrige Zeit
  ist ausgegraut.

### Schicht-Zeitleiste und Schichtlänge vs. Ergebnis (`schichtGrafik`)
- Zeitleiste: eine Zeile je Feldspieler, gruppiert nach Hauptreihe (meiste
  Eiszeit); Balken = Schicht in der Farbe der Reihe, dicker Rahmen =
  länger als `KZ.SCHICHTPHASEN_S[1]`; schraffiert = Pause in der Rotation
  (6er-Gruppe); + Tor / − Gegentor auf dem Feld. Rechts Eiszeit und
  Einsätze = Spielertabelle (Summenprobe).
- Punktwolke: jede Schicht aus „Schichtverlauf“ ein Punkt (x = Länge,
  y = eigene minus Gegner-Schussversuche), Mittelwert je Schichtphase.
  Blockmodell „Alle“: V-Einheiten und Sonderreihen.

### Ballbesitz-Fluss (`ballbesitzFluss`)
- Sankey über alle eigenen Ketten aus Durchgang 2: Start (Ballgewinn,
  loser Ball, Bully, Freischlag, Torwart, ohne) → Anzahl Pässe (0, 1–2,
  3–4, 5+) → Ende (Tor, Schuss aufs Tor, geblockt, vorbei, Fehlpass,
  Ballverlust, weggeschlagen, Unterbrechung, offen). Breite = Anzahl
  Ketten. Daneben Tabelle „Schussquote je Start“.
- Kette zählt zu Drittel/Situation ihres Beginns, Reihe = Reihe beim
  ersten Kontakt. Summen = Anzahl Ketten und Kettenenden der Tabellen
  (HD-MA 153 Ketten).

### Duo-Matrix (`duoMatrix`)
- Werte aus der Duo-Tabelle (Paare ab `KZ.DUO_MIN_S`, gleiche Stärke bzw.
  gewählte Situation): CF %, Plus/Minus (Tore mit beiden auf dem Feld,
  ohne Penaltys), gemeinsame Zeit, Pässe zwischen beiden. Sortiert nach
  Reihe bzw. Einheit (Blockmodell: V1 … dann A1 …).

### Torwart-Ansicht (`torwartAnsicht`)
- Je Torhüter nur Gegnerschüsse, während er im Tor stand: Karte der
  Schüsse aufs Tor mit Paradenart (Buchstabe), Fangquote je Zone und
  Schussart, Paradenarten, Liste der Gegentore. Fangquote = gehalten ÷
  aufs Tor wie Tabelle „Torhüter“.

### Spieler-Steckbrief (`steckbrief`)
- Klick auf den Namen öffnet den Steckbrief: Kopf (Positionen, Reihe(n)
  bzw. Einheit(en), Eiszeit, Einsätze, Ø Schicht, Pausen in der Rotation
  bei 6er-Gruppen), Kacheln aus derselben Zeile wie die Spielertabelle,
  eigene Schusskarte, Top-5-Passpartner, Eiszeit und CF % je Drittel,
  Szenenliste.
- „Drucken / PDF“ bzw. „Alle drucken“ über den Browser-Druck: eigener
  Druckbereich, hell, eine A4-Hochseite je Spieler.

### Saison (`saison`)
- Hauptreiter „Saison β“. Spiele = JSON-Sicherungen (mehrere auf einmal)
  oder ein Saison-Export. Spieldaten in IndexedDB, Liste und
  Spielerzuordnung in localStorage. „Saison exportieren“ schreibt alle
  Saisonspiele und die Zuordnung in eine JSON-Datei, „Saison importieren“
  liest sie wieder (gleiche Spiel-ID wird ersetzt). Hinweis in der
  Ansicht: „Saisondaten liegen nur in diesem Browser – regelmäßig
  exportieren.“ Speicherfehler (voll, privater Modus) werden gemeldet; die
  Saison gilt dann bis zum Neuladen.
- Berechnung: Jedes Spiel wird mit derselben Logik wie die
  Einzelauswertung gerechnet. `mitSpiel()` setzt `game`/`events`
  vorübergehend auf das Saisonspiel; solange sind alle Schreibzugriffe für
  das aktuelle Spiel (Autosave, Sitzung, Vorlagen, Änderungs-Hook) und jedes
  Rendern der Erfassung/des Overlays gesperrt; Wiederherstellen in
  `finally`, auch bei einem Fehler. Ein Spiel mit Fehler erscheint als
  „nicht berechnet“, die übrigen werden gezeigt.
- Großfeld und Kleinfeld nie gemischt (Umschalter, wenn beide vorkommen).
  Der zentrale Situationsfilter gilt auch hier (Überschrift und
  Dateizusatz wie in der Einzelauswertung).
- Spielerzuordnung: 1. gleiche Kader-ID, 2. gleiche Rückennummer und
  gleicher Name, sonst eigener Spieler. Gleiche Nummer mit anderem Namen
  oder gleicher Name mit anderer Nummer erscheint unter „Spielerzuordnung
  prüfen“ („gleicher Spieler wie …“); die Wahl wird pro Gerät gemerkt und
  mit exportiert.
- „Spiele mit Daten“: je Spiel Ergebnis, Schüsse, CF %, Pass %,
  Ballbesitz und Datenlage (D2 = Ballbesitzketten, Erg. = Ergebnis der
  Gegnerschüsse, Ort = Schussorte).
- Spieler-Saisontabelle: Summen über alle Spiele, unabhängig vom
  Reihenmodell; Quoten aus den Summen. Werte aus Durchgang 2 nur aus
  Spielen mit Durchgang 2, Blocks nur aus Spielen mit Ergebnis der
  Gegnerschüsse; „/10“ bezieht sich nur auf die Zeit in diesen Spielen
  (Basis wie in der Einzelauswertung: Eiszeit bzw. geschätzte Spielzeit).
- Reihen-Saisontabelle nur über Spiele mit gleichem Reihenmodell und
  gleichen Einheitennamen; sonst Reihen bzw. Einheiten je Spiel.
- Trends: ein Punkt je Spiel (chronologisch), je Spieler oder je Reihe;
  grau bei n < 5, Lücke bei „nicht erfasst“. Saison-Schusskarten (alle,
  je Reihe, je Spieler) aus Spielen mit Schussorten. Saison-Duo-Matrix:
  Summen je Paar, Mindestzeit `KZ.DUO_MIN_S` auf die Saisonsumme.
- Excel `VfB_Ulm_Saison_<Datum>_experiment.xlsx` (mit `_GF`/`_KF`, wenn
  beide vorkommen, und Situationszusatz): Spiele mit Daten, Spieler
  Saison, Reihen Saison, Langformat (je Spiel eine Zeile pro Spieler),
  Grafiken (Saison-Schusskarten, Duo-Matrix).

### Highlights für Social Media (`highlights`)
- Szenenauswahl „Highlights“: Tore, Penaltys, eigene Schüsse aus dem Slot,
  Paraden „gefangen“ bei Gegnerschüssen aus dem Slot, Markierungen
  „Social Media“. Fehlt die Grundlage (Schussorte, Ergebnis der
  Gegnerschüsse, Paradenarten, Markierungen), steht die Kategorie mit
  „nicht erfasst“ in der Auswahl. Reihenfolge chronologisch,
  überlappende Szenen zusammengefasst; je Szene ein Haken (abgewählte
  Szenen fehlen in Wiedergabe, CSV und .bat).
- Vorlauf/Nachlauf: Tor 7 s / 4 s (`CLIP_VN_HIGHLIGHT`), alle anderen wie
  `CLIP_VN`.
- ffmpeg-.bat mit Formatwahl: 16:9 wie bisher oder 9:16 Hochformat
  (1080 × 1920): Hintergrund = Bild vergrößert, beschnitten und unscharf
  (`boxblur`), davor das ganze Bild in voller Breite mittig – nichts wird
  abgeschnitten. Dateiname mit `_9x16`. Kurzanleitung für Instagram im
  Playlist-Bereich.

## Entscheidungen (geklärt nach Plan-Review)
- Startart: file:// per Doppelklick.
- Excel-Export: ExcelJS als zweite Datei `exceljs.min.js` neben der HTML
  (früher SheetJS `xlsx.full.min.js`, entfernt, weil es keine Formatierung
  schreiben kann).
- Ballgewinn-Definition (Hilfetext): „Gewinn durch Zweikampf oder Abfangen
  von Pässen. Gezählt nur, wenn der Ball nicht sofort wieder verloren wurde.“
- Tore: Durchgang 1 (J/H) ist maßgeblich (Feldbesetzung für Plus/Minus),
  Durchgang 2 dient nur dem Abgleich.
- Strafen: ÜZ/UZ-Reihe wird manuell gesetzt (4/5); nach P erscheint nur ein
  Hinweis „ÜZ/UZ-Reihe setzen?“.
- Torwartwechsel wie Einzelwechsel (Rechtsklick auf Torwart-Button);
  gezogener Torwart über Reihe „Spezial“ mit 6 Feldspielern.

## Export
Excel-Export im Stil der VfB-Vorlage
(`VfB_Ulm_2026-10-18_SG_Heidelberg-Mannheim_Auswertung.xlsx`, Logik aus
`Referenz_Excel-Layout.py` nach JavaScript übertragen). Bibliothek: ExcelJS
(`exceljs.min.js` neben der HTML, offline), weil die freie SheetJS-Version
keine Formatierung schreibt. Dateiname: `VfB_Ulm_<Datum>_<Gegner>_Auswertung.xlsx`.

Blätter: „Gesamt“, „1. Drittel“, „2. Drittel“, „3. Drittel“ (plus
„Verlängerung“, falls erfasst), „Passmatrix“, (Experiment) „Corsi“,
„Ballbesitz“, „Umschalten“, „Spielstand“, „Duos“, „Über-Unterzahl“,
(Experiment, Blockmodell) „Kombinationen“, dann „Ereignisse“. Im
Experimentmodus Dateiname `…_Auswertung_experiment.xlsx` und Hinweis in
jedem Blatt. Situationsfilter (Experiment): Das Excel übernimmt den
gewählten Filter für alle Blätter (auch „Schüsse“ und „Ereignisse“);
Dateiname mit `_gleicheStaerke`, `_Ueberzahl` bzw. `_Unterzahl`, oben in
jedem Blatt „Nur Überzahl (Situationsfilter …)“ (am Titel in A1,
„Ereignisse“ in J1 bzw. L1); CF/CA/CF % im Kennzahlen-Block mit
Situation („CF (ÜZ)“). Die früheren
Rohdaten-Blätter entfallen; Formeln verweisen direkt auf Zellen der
formatierten Blätter. Jede Formel wird mit ihrem Ergebnis gespeichert, damit
auch Programme ohne Neuberechnung die Werte zeigen.

### Statistik-Blätter (Gesamt und je Drittel)
- Spieler als Spalten ab E, gruppiert nach Stammreihe laut Setup (erste
  Reihe 1–3, in der ein Spieler steht; dann ggf. „Weitere“, dann Torwart),
  jede Gruppe mit dickem Kasten; danach „Alle“ (Formeln) und „Anteil“.
- Kopf: Zeile 1 Vorname (Kommentar „#Nr Name (Position)“), Zeile 2 Nr
  (Format `"#"@`), Zeile 3 tatsächlich gespielte Reihen im Blatt-Zeitraum
  (z. B. „R1 / R2“).
- Zeilenblöcke (Füllfarbe): Shiftlänge `FFFF00` (Zeit gesamt, /Einsatz,
  Einsätze) · Ballbesitz `F4B183` (Ballgewinn, Ballverlust, Bilanz) ·
  Schuss `FF99FF` (ins Tor, aufs Tor, geblockt, vorbei, Gesamt) · Bully
  `92D050` (gewonnen, nicht) · Pässe `9DC3E6` (erfolgreich, nicht, gesamt,
  erfolgreich %) · +/− `D9D9D9` · (Experiment) Kennzahlen β `D9C3E9` (Spielzeit gesch.,
  CF, CA, CF % als Formel, CF % rel. in Prozentpunkten, Ballbesitzanteil
  (Netto-Video), n Ballbesitzketten, Konter verursacht; Torhüter ohne Corsi; „Alle“ nur bei Konter, weil
  CF/CA für alle Spieler auf dem Feld zählen). Schrift durchgehend
  Calibri 11 (wie die Vorlage-Datei).
- Zeiten als Excel-Zeit `[m]:ss`, Quoten `0%`, Bilanz und +/− `+0;-0;0`.
  Rohwerte als Zahlen; Summen, Quoten, /Einsatz, Bilanz, „Alle“ und
  „Anteil“ (Schussarten, Bully) als Formeln.
- Legende: Tor `FFC000`, Gegentor `FF7C80`, Drittelbeginn fett
  unterstrichen; Hinweis „Zeiten = Videozeit ohne Unterbrechungen
  (Timeouts, Tor bis Anspiel, Verletzungen)“. (Experiment) „Zeit gesamt =
  Videozeit ohne Stillstände …; Spielzeit (gesch.) = × Faktor des Drittels“
  und Hinweise zu Stichprobe und Ballbesitzanteil.
- Reihenvergleich (Reihe 1–3, ÜZ, UZ, ggf. Spezial/ohne Reihe, Gesamt;
  Blockmodell: V-Einheiten statt Reihe 1–3, „Gesamt“ = V-Einheiten +
  Sonderreihen, darunter ohne Summe die Zeilen „A1 (Angriff)“ …):
  Eiszeit, Schüsse, Gegnerschüsse, Tore, Gegentore und je /10′ als
  Formel bezogen auf die Eiszeit in Spalte C (`IFERROR(E/(C*144),"–")`);
  Farbskala bei Gegnerschüssen /10′ in Reihe 1–3 (grün `C6EFCE` = wenig,
  rot `FFC7CE` = viel).
- (Experiment) Reihenvergleich ab Spalte M: M Spielzeit (gesch.), /10′
  dann auf Spalte M (`IFERROR(E/(M*144),"–")`); N CF %, O n (CF+CA),
  P Ballbesitzanteil (Netto-Video), Q n (Ketten), R längste Phase,
  S Konter gegen uns, T Gegenpressing, U n (Verluste), V–X CA/10′ je
  Schichtphase (0–45 s, 45–90 s, über 90 s). Die Spalten werden je
  Schalter fortlaufend vergeben (ohne `stichprobeN` entfallen die
  n-Spalten).
- (Experiment) Quoten mit Stichprobe n < 5 grau und kursiv (auch „Anteil“,
  Pass % in der Passmatrix).
- Schichtliste je Reihe (Blockmodell: je Einheit, V vor A, danach die
  Sonderreihen), Überzahl, Unterzahl (ggf. Spezial): Nettodauer
  ohne Unterbrechungen. Eine Schicht beginnt mit einem Reihenwechsel
  (Doppeldruck zählt nicht) oder am Drittelbeginn für die Reihe, die noch
  auf dem Feld steht. Tor-/Gegentor-Schichten eingefärbt, erste Schicht
  jedes Drittels fett unterstrichen, bei ÜZ/UZ die Spieler daneben, unten
  Σ und Ø als Formeln.
- Fixierung bei E4, Zoom 90 %, Querformat, eine Seite breit.

### Passmatrix
- Erklärungstext oben.
- Gesamtmatrix als Heatmap (Farbskala weiß → `BDD7EE` → `2E75B6`, Nullen
  leer, Diagonale grau), sortiert nach Stammreihen, Kästen um die Blöcke
  einer Stammreihe; rechts gespielt, Fehlpässe, Pass-%; unten „erhalten“.
- Je eine Matrix für Reihe 1, 2, 3 auf dem Feld mit allen Spielern, die in
  dieser Reihe gespielt haben (inkl. Aushelfer), plus Torwart. Jeder Pass
  zählt zu der Reihe, die zum Zeitpunkt des Passes auf dem Feld stand
  (genauer als die Vorlage, die die Reihe beim Kettenbeginn nimmt);
  Fehlpässe nur in dieser Reihe. Darunter: alle Pässe dieser Reihe und
  davon mit Spielern außerhalb der Reihe (Wechsel während Ballbesitz).
  Zusätzlich eine Matrix „Überzahl“, falls dort Pässe erfasst sind.
- Top-15-Passduos (A → B, B → A, gesamt, Stammreihen), Werte als
  Verweise auf die Gesamtmatrix; Sortierung nach Anzahl, bei Gleichstand
  wie die Vorlage.

### Kennzahlen-Blätter (Experiment: Corsi, Ballbesitz, Umschalten, Spielstand, Duos, Über-Unterzahl)
- Gleiche Tabellen (Spalten, Zeilen, Werte) wie unter „Erweiterte
  Kennzahlen“ in der Auswertung; die Bildschirmtabellen und der Export
  nutzen dieselben Funktionen.
- Je Blatt untereinander die Blöcke Gesamt, 1., 2., 3. Drittel (plus
  Verlängerung); nicht erfasste Drittel mit „nicht erfasst“.
- Corsi: je Situation (5 gegen 5 bzw. gleiche Stärke, Überzahl,
  Unterzahl, Spezial) Reihen mit Team-Summe und Feldspieler. Ballbesitz:
  Reihen mit Team, Spieler (Feldspieler, Torhüter). Umschalten: Reihen mit
  Team, Spieler. Spielstand: Team und Reihen nach Spielstand. Duos: alle
  Paare (ohne Filter). Über-Unterzahl: Überzahl und Unterzahl.
- Werte als Zahlen mit Format: Zeiten `[m]:ss`, Anteile `0%`, CF % rel.
  `+0" PP"`, /10-Werte `0.0`; fehlende Werte „–“.
- Rechts neben jeder Quote eine Spalte „n“ (Stichprobe); Quote und n grau
  und kursiv bei n < 5.

### Ereignisse
- Alle Rohdaten (Zeit, Sekunden, Drittel, Typ, Details, Reihe auf dem
  Feld), Kopfzeile fett/grau und fixiert, Autofilter, lesbare
  Spaltenbreiten.
- (Experiment, `gegnerschussErgebnis`) Spalten G „Ergebnis β“ und
  H „Blocker β“; Experiment-Hinweis dann in J1.

### Ergebnis von Gegnerschüssen im Excel (Experiment)
- Statistik-Blätter, Kennzahlen-Block: Blocks (mit „Alle“), Blocks /10′,
  Gegner aufs Tor (Feld), Fenwick gegen (Feld), Paraden (TW),
  Fangquote (TW, grau bei n < 5).
- Reihenvergleich, fortlaufend nach den übrigen Kennzahl-Spalten (bei
  Heidelberg-Mannheim Y–AM): Gegner aufs Tor, geblockt, vorbei, Ergebnis
  unbekannt (mit Summe), je /10′, Anteil aufs Tor und Blockquote (je mit n),
  FF, FA, FF % (mit n).

### Schusskarten und Schüsse im Excel (Experiment, `schussort`)
- Blatt „Schusskarten“: oben Legende und Zonen; je Block Überschrift
  (Reihe, Eiszeit), zwei Bilder (Halbfeld eigene / Gegnerschüsse, PNG aus
  derselben Zeichenfunktion wie am Bildschirm, Druckfarben, 3-fache
  Auflösung) und darunter die Zonentabelle. Blöcke: Gesamt, jede normale
  Reihe mit Eiszeit, Überzahl und Unterzahl zusammengefasst. A4 quer, auf
  Seitenbreite skaliert, ein Seitenumbruch je Block.
- Blatt „Schüsse“: eine Zeile pro Schussversuch (eigene inkl. Tore nur aus
  Durchgang 1, Gegnerschüsse und Gegentore wie bei Corsi): Zeit, Sekunden,
  Drittel, Team, Reihe auf dem Feld, Schütze, Ergebnis, Blocker, x und y in
  Metern (x quer, + = rechts aus Sicht des Schützen; y = Abstand vor der
  Torlinie, negativ = hinter dem Tor), Distanz, Winkel, Zone, Ort in
  Kamerasicht; dazu „Schussart β“ und „Nach der Parade β“. Autofilter.
- Statistik-Blätter: Kennzahlen-Zeilen „Schüsse aus dem Slot“ und „Ø
  Schussdistanz (m)“; Reihenvergleich: Slot-Anteil eigene/Gegner (je mit n)
  und Ø Distanz eigene/Gegner.
- Hinweis „Experimentmodus …“ oben wie bei allen Blättern.

### Kombinationen (Experiment, `reihenmodelle`, nur Blockmodell)
Je Abschnitt (Gesamt, Drittel) eine Matrix Verteidigung × Angriff mit
Zeilen- und Spaltensumme; je Zelle Zeit (Videozeit ohne Stillstände, nur
gleiche Stärke), CF % (Schüsse für:gegen), Tore:Gegentore und Plus/Minus
(ohne Penaltys). In den Statistik-Blättern sind die Spieler im Blockmodell
nach Einheiten gruppiert (V1, V2, …, A1, …).

### Prüfung (20.10.2026)
- Mit dem Spiel Heidelberg-Mannheim (nachgebaut aus dem Blatt
  „Ereignisse“ des bisherigen Exports) stimmen alle Werte mit der
  Referenzdatei überein (Abweichungen nur durch Rundung der alten
  Rohdaten: Zeiten ≤ 0,4 s, /10′-Werte ≤ 0,006); Layout (Farben, Rahmen,
  Schrift, Formate, Fixierung, Farbskalen) identisch. Alle Formeln ohne
  Fehler nachgerechnet (HyperFormula).
- Im Experimentmodus weichen Eiszeit (Tor-Pausen abgezogen) und /10′
  (geschätzte Spielzeit statt Eiszeit) bewusst von der Referenzdatei ab;
  im Standardmodus nicht (siehe „Standard- und Experimentmodus“, Prüfung
  27.10.2026).

- JSON-Export aller Rohdaten (für späteren Import ins Analytics Center),
  unverändert: Kennzahlen werden immer neu berechnet.

## Kennzahlen – Definitionen
(Experiment) Alle Kennzahlen dieses Abschnitts sind im Experimentmodus,
außer in Abschnitt 11 „Gegentor zählt als Gegnerschuss“, die Bully-Warnung
und der Check „Tor ohne Bully“ (Standard); die automatische Tor-Pause aus
Abschnitt 11 ist Experiment (`autoTorPause`).

Alle Kennzahlen werden ausschließlich aus bereits erfassten Daten
berechnet (Wechsel, Besetzungen, Unterbrechungen, Tore, Strafen, Bullys,
Gegnerschüsse, Ballbesitzketten mit Zeit jedes Kontakts sowie
tStart/tEnde), rückwirkend auch für ältere Spiele. Keine neuen Tasten oder
Eingaben. Die Zeitfenster stehen als Konstanten `KZ` oben im Code
(nicht im Setup änderbar). Unter „Festlegung“ stehen die bei der Umsetzung
geklärten Punkte.

### 0. Grundlagen (für alle Kennzahlen)
**Auf dem Feld:** Wer zu einem Zeitpunkt t auf dem Feld steht, ergibt sich
aus Wechseln, Einzelwechseln und der Besetzung des Drittels
(`lineupAt(t)`). Ein Ereignis zählt für alle Spieler, die zum Zeitpunkt
des Ereignisses auf dem Feld stehen (eigener Schuss: Zeit des Schusses =
tEnde der Kette; Gegnerschuss/Gegentor: Ereigniszeit). Torhüter werden in
Spielertabellen getrennt ausgewiesen.

**Geschätzte Spielzeit (Netto):** Bei Ball im Aus läuft die Uhr nicht. Die
Videozeit (auch nach Abzug der O-Unterbrechungen) ist deshalb länger als
die Spielzeit.
- Setup: „Drittellänge (min)“ und „Verlängerung (min)“.
- Pro Drittel: Faktor = Drittellänge ÷ Netto-Videozeit des Drittels
  (Drittelbeginn bis Drittelende minus O-Unterbrechungen).
- Geschätzte Spielzeit eines Spielers/einer Reihe = Summe (Netto-Videozeit
  je Drittel × Faktor des Drittels).
- In der Auswertung beide Spalten: „Eiszeit (Video)“ und „Spielzeit
  (geschätzt)“. Alle Werte „pro 10 min“ beziehen sich auf die geschätzte
  Spielzeit.
- Hinweistext: „Spielzeit geschätzt: Stillstand bei Ball im Aus wird
  gleichmäßig über das Drittel verteilt angenommen.“
- Faktor je Drittel in der Auswertung anzeigen (typisch 0,8–0,9).
- Festlegung: Standard Drittellänge 20 min (GF und KF), Verlängerung 10 min.
  Leeres Feld → Faktor 1 mit Hinweis. Die Tor-Pause (Tor/Gegentor bis zum
  nächsten Bully, höchstens 3 min) zählt wie eine O-Unterbrechung auch bei
  der Netto-Videozeit für den Faktor; Überschneidungen mit O werden nicht
  doppelt abgezogen.

**Ballbesitzphase:** Zwei Ketten werden zu einer Phase zusammengefasst, wenn
die erste mit Fehlpass oder Ballverlust endet und die nächste eigene Kette
höchstens 2 s nach deren Ende beginnt, ohne dass dazwischen ein
Gegnerschuss, Gegentor, eine Unterbrechung oder ein Drittelende liegt.
Ketten bleiben in den Rohdaten unverändert; Phasen sind nur eine
Auswertungssicht. Beide Zählungen (Ketten und Phasen) ausweisen.
- Festlegung: Phasendauer = Beginn der ersten bis Ende der letzten Kette
  (inkl. Lücken ≤ 2 s) minus O-Unterbrechungen. Phasenwerte zählen für die
  Reihe bzw. die Spieler auf dem Feld bei Phasenbeginn.

**Spielstand:** Aus Tor/Gegentor für jeden Zeitpunkt den Spielstand
berechnen (Führung / Gleichstand / Rückstand aus Ulmer Sicht).
- Festlegung: Ein Tor zählt noch zum Spielstand davor.

### 1. Corsi (Schussversuche für/gegen auf dem Feld)
Pro Spieler (Feldspieler) und pro Reihe:
- CF = eigene Schüsse (alle Ergebnisse: Tor, gehalten, geblockt, vorbei),
  während er auf dem Feld steht.
- CA = Gegnerschüsse + Gegentore (ein Gegentor nicht doppelt zählen, wenn
  ±3 s ein Gegnerschuss erfasst ist), während er auf dem Feld steht.
- CF % = CF ÷ (CF + CA).
- CF/10 und CA/10 pro 10 min geschätzter Spielzeit.
- CF % relativ = CF % mit ihm auf dem Feld − CF % ohne ihn (gleiche Drittel).
- Zusätzlich für eigene Schüsse: Schüsse aufs Tor % = (Tor + gehalten) ÷
  alle eigenen Schüsse, geblockt %.

Getrennt nach Situation: 5 gegen 5 / Überzahl / Unterzahl (aus der Reihe
auf dem Feld). Hauptwert in der Spielertabelle: 5 gegen 5.
- Festlegung: Eigene Schüsse = Ketten aus Durchgang 2 mit Ende Schuss plus
  Ulmer Tore aus Durchgang 1 ohne Torschuss in Durchgang 2 (±3 s). Reihe
  „Spezial“ ist eine eigene Situation (nicht 5 gegen 5); im KF heißt
  5 gegen 5 „gleiche Stärke“. CF % relativ: nur Drittel, in denen er
  gespielt hat, gleiche Situation, in Prozentpunkten. Torhüter ohne Corsi.
- Festlegung: Gegnerschüsse sind alle Versuche (auch geblockt/vorbei).
  Ohne den Schalter `gegnerschussErgebnis` sind sie ohne Ergebnis erfasst;
  dann für den Gegner kein Fenwick und kein „aufs Tor %“, Hinweis
  „Ergebnis der Gegnerschüsse nicht erfasst“. Mit Schalter: siehe
  Abschnitt 13. Die Corsi-Spalten heißen „eigene aufs Tor %“ und
  „eigene geblockt %“.

### 2. Ballbesitzzeit
- Dauer jeder Kette = tEnde − tStart minus Überschneidung mit
  O-Unterbrechungen.
- Pro Reihe und pro Spieler (auf dem Feld): Ballbesitzzeit gesamt, Anteil an
  der geschätzten Spielzeit (Ballbesitzzeit mit dem gleichen Drittel-Faktor
  umrechnen), Ø und Median der Phasendauer, längste Phase, Phasen ≥ 20 s.
- Bei Ketten über einen Reihenwechsel: die Zeit anteilig der Reihe
  zuordnen, die zum jeweiligen Kontaktzeitpunkt auf dem Feld stand.
- Prüfliste: Ketten mit mehr als 8 s zwischen zwei Kontakten (klickbar,
  springt ins Video), weil dort eine Unterbrechung in der Kette stecken kann.
- Festlegung (27.10.2026): Rechnung bleibt (Faktor auf beiden Seiten, also
  Ballbesitz ÷ Netto-Videozeit auf dem Feld). Spaltenüberschrift „Anteil an
  Netto-Videozeit“ statt „Anteil an Spielzeit“, Hinweis: „Stillstand bei
  Ball im Aus nicht herausgerechnet; exakt erst mit Spieluhr.“ Gilt für alle
  Ballbesitzanteile (Spieler-, Reihen-, Spielstand-, Über-/Unterzahl-
  Tabellen) auf dem Bildschirm und im Excel.

### 3. Umschalten
- Konter gegen uns: Gegnerschuss oder Gegentor innerhalb von 10 s nach dem
  Ende einer eigenen Kette mit Fehlpass oder Ballverlust (ohne eigene Kette
  dazwischen). Pro Reihe und pro Spieler, der den Ball verloren hat
  (Anzahl, und davon Gegentore). Gegentore zusätzlich mit Fenster 20 s.
- Eigene Konter: Kette mit Start „Ballgewinn“ oder „loser Ball“, die
  innerhalb von 10 s nach tStart mit einem Schuss endet. Pro Reihe und pro
  Ballgewinner/Schütze. Ausgenommen sind zweite Chancen (siehe unten).
- Gegenpressing-Erfolg: Anteil der eigenen Fehlpässe/Ballverluste, nach
  denen innerhalb von 5 s wieder eine eigene Kette beginnt (ohne
  Gegnerschuss dazwischen). Pro Reihe.
- Festlegung: Konter zählen je Ballverlust (höchstens einmal); die
  20-s-Gegentore stehen in einer eigenen Spalte. „Ballgewinn“ als Start nur
  bei ausdrücklich gedrückter Taste A, „loser Ball“ immer. Alle Fenster
  netto (ohne O-Unterbrechungen). Gegenpressing: außer Gegnerschuss
  unterbrechen auch Gegentor, Unterbrechung und Drittelende (wie bei
  Phasen).
- Festlegung (27.10.2026): Beim Gegenpressing zählt als Rückeroberung nur
  eine neue Kette mit Start „Ballgewinn“ (Taste A) oder „loser Ball“, kein
  Freischlag, kein Torwart, kein unbekannter Start. Eigene Konter mit Start
  „Torwart“ (auch vorausgewählt nach Gegnerschuss) werden zusätzlich
  gezählt, aber in eigenen Spalten: „Starts Torwart“, „Konter nach
  Torwart-Start“ (Reihe) und „Konter nach Torwart-Start als Schütze“
- Festlegung (17.11.2026): Eine eigene Kette, die ≤ 3 s (`KZ.ABPRALLER_S`,
  netto) nach einem eigenen Schuss mit Ergebnis gehalten, geblockt oder
  vorbei beginnt, ist eine **zweite Chance** (Abpraller) und kein eigener
  Konter. Grund: der lose Ball nach dem eigenen Schuss ist meist ein
  Abpraller im Angriffsdrittel, kein Umschalten aus der Verteidigung – die
  Kennzahl „eigene Konter“ war dadurch zu hoch (Heidelberg-Mannheim: 5 von
  19). Gilt für die Spalten „eigene Konter“, „als Ballgewinner“, „als
  Schütze“ und für die Schussart „Konter“; „Ballgewinne + lose Bälle“ und
  Gegenpressing bleiben unverändert. Nur Experimentmodus.
  (Spieler); die bisherigen Spalten enthalten sie nicht.

### 4. Schichtverlauf (Ermüdung)
Pro Reihe: CF/10 und CA/10 getrennt nach Schichtphase 0–45 s / 45–90 s /
über 90 s (Netto-Sekunden seit Schichtbeginn, O-Unterbrechungen
abgezogen). Dazu die Spielzeit je Phase (Zellen mit < 2 min Spielzeit
grau/kursiv). Als kleines gruppiertes Balkendiagramm in der Auswertung.

### 5. Bully-Wert
Pro Bullyspieler und pro Reihe:
- gewonnen → eigener Schuss innerhalb 10 s
- verloren → Gegnerschuss (oder Gegentor) innerhalb 10 s
- dazu Bullys nach Anlass: Drittelbeginn / nach Gegentor / nach eigenem
  Tor / sonstige (Anlass = letztes Drittelbeginn/Tor/Gegentor seit dem
  vorherigen Bully).

### 6. Spielstand
CF %, Ballbesitzanteil und Gegnerschüsse/10 getrennt nach Führung /
Gleichstand / Rückstand (Team gesamt und pro Reihe), jeweils mit
Spielzeit in diesem Zustand.

### 7. Duos (mit/ohne)
Für jedes Spielerpaar mit mindestens 3 min gemeinsamer geschätzter
Spielzeit: gemeinsame Spielzeit, CF % zusammen, CF % Spieler A ohne B,
CF % Spieler B ohne A, Pässe zwischen beiden. Tabelle sortiert nach
gemeinsamer Spielzeit, filterbar nach Spieler.
- Festlegung: nur Feldspieler, Zeiten und CF % bei 5 gegen 5.

### 8. Über- und Unterzahl
Aus Strafen und den Reihen ÜZ/UZ:
- Anzahl Überzahlen / Unterzahlen, Spielzeit, Schüsse für/gegen, Tore
  für/gegen.
- Überzahlquote = ÜZ-Tore ÷ Überzahlen, Unterzahl überstanden % =
  1 − UZ-Gegentore ÷ Unterzahlen.
- Pässe pro Ballbesitz und Ballbesitzanteil in Überzahl.
- Festlegung: 2 min, 2+2 min, 5 min und Matchstrafe zählen je als eine
  Über- bzw. Unterzahl, 10 min nicht. Spielzeit = solange die ÜZ- bzw.
  UZ-Reihe auf dem Feld steht; endet eine Über- oder Unterzahl vorzeitig
  durch ein Tor, zählt nur die tatsächlich gespielte Zeit. Penaltys zählen
  nie als Über-/Unterzahl.
- Festlegung (Update A): ÜZ und ÜZ 2 bzw. UZ und UZ 2 werden für alle
  Über-/Unterzahl-Kennzahlen zusammengefasst (Anzahl, Quote, Spielzeit,
  Schüsse, Tore, Pässe pro Ballbesitz, Ballbesitzanteil); die Situation
  einer Reihe (`sitOf`) kommt aus `LINES` (ÜZ 2 = Überzahl, UZ 2 =
  Unterzahl). Im Reihenvergleich sind ÜZ 2 und UZ 2 eigene Zeilen (nur mit
  Eiszeit), ebenso in der Excel-Schichtliste; die Excel-Matrix „Überzahl“
  fasst ÜZ und ÜZ 2 zusammen. Alle Reihenlisten im Code werden aus `LINES`
  abgeleitet (Reihenfolge 1, 2, 3, ÜZ, ÜZ 2, UZ, UZ 2, Spezial).

### 9. Rollen im Passnetzwerk
Pro Spieler: Pässe gespielt, Pässe erhalten, Anteil an allen Pässen des
Teams (gespielt + erhalten), Anzahl verschiedener Passpartner, häufigster
Passpartner. Im Passnetzwerk optional die Knotengröße nach „beteiligt
an %“.

### 10. Szenen per Klick abspielen (Clip-Playlist)
- Jede Zahl in der Auswertung ist anklickbar (Spielertabelle,
  Reihenvergleich, Corsi, Konter, Bully-Wert, Passmatrix-Zelle usw.). Ein
  Klick öffnet eine Playlist der zugrunde liegenden Ereignisse und spielt
  sie im Videofenster nacheinander ab.
- Vorlauf/Nachlauf je Ereignistyp (Konstante `CLIP_VN`): Tor / Gegentor
  7 s / 3 s · Schuss / Gegnerschuss 5 s / 2 s · Ballverlust / Fehlpass
  4 s / 4 s · Bully 2 s / 6 s · Ballbesitzkette tStart − 2 s bis tEnde + 2 s ·
  sonst 4 s / 3 s. Überlappende Clips werden zusammengefasst.
- Steuerung: nächste/vorherige Szene (N/V), Pause, Liste der Szenen mit
  Zeit und Beschreibung, aktuelle Szene hervorgehoben.
- Export der Playlist als CSV-Schnittliste (Start, Ende, Beschreibung) und
  als `.bat` für ffmpeg (schneidet und fügt zu einer Datei zusammen; ffmpeg
  muss lokal installiert sein, Kurzanleitung im Tool).
- Schnellauswahl „Alle Tore“, „Alle Gegentore“, „Alle Schüsse von …“.
- Festlegung: Anzahlen → die gezählten Ereignisse; Zeiten → die Schichten
  bzw. Ketten; Quoten → Zähler und Nenner; Passmatrix-Zelle → die Ketten
  mit diesem Pass. Solange die Playlist offen ist, steuern N/V/Esc die
  Playlist, die Videotasten funktionieren, alle anderen Erfassungstasten
  sind gesperrt. Die `.bat` erwartet die Videodatei im selben Ordner und
  kodiert neu (libx264, CRF 20), damit die Schnitte bildgenau sind.

### 11. Kleinere Punkte
- Ein Gegentor zählt automatisch auch als Gegnerschuss der Reihe auf dem
  Feld (nicht doppelt, wenn ±3 s ein Gegnerschuss erfasst ist).
- Zeit zwischen Tor/Gegentor und dem nächsten Bully zählt nicht als
  Eiszeit (wie eine O-Unterbrechung); bereits mit O markierte Tor-Pausen
  werden nicht doppelt abgezogen. Plausibilitätscheck, wenn nach einem Tor
  3 min lang kein Bully erfasst ist.
- Bully-Warnung „kein Bullyspieler“.

### 12. Stichprobe n
Neben jeder Quote und jedem Prozentwert steht die Anzahl n, auf der er
beruht; Werte mit n < 5 (Konstante `KZ.MIN_N`) grau/kursiv, auf dem
Bildschirm und im Excel. n je Quote:
- CF %, CF % relativ, CF % in Duos/Spielstand: CF + CA (mit ihm bzw. in der
  Situation)
- eigene aufs Tor %, eigene geblockt %: eigene Schüsse (CF)
- Bully %: Bullys; Pass %: Pässe + Fehlpässe; Gegenpressing: Fehlpässe +
  Ballverluste; Bully-Wert-Quoten: gewonnene bzw. verlorene Bullys
- Ballbesitzanteil: Ballbesitzketten mit Kontakt der Reihe/des Spielers
  bzw. im Spielstand (Team: alle Ketten); Über-/Unterzahl: Ketten mit
  Beginn in ÜZ/UZ
- Überzahlquote / Unterzahl überstanden: Anzahl Strafen
- beteiligt an % (Passnetzwerk): Pässe des Teams
- Anteil aufs Tor, Blockquote (Gegner): Gegnerschüsse mit bekanntem
  Ergebnis; FF %: FF + FA; Fangquote: Paraden + Gegentore

### 13. Ergebnis von Gegnerschüssen (Experiment, `gegnerschussErgebnis`)
- Ergebnis je gegnerischem Schussversuch: Gegentor (auch Gegnerschuss mit
  Gegentor ±3 s) = Tor; sonst gehalten / geblockt / vorbei wie erfasst;
  fehlt es: unbekannt. Gehalten = aufs Tor, Torwart hält (auch
  abgefälscht, wenn er trotzdem aufs Tor kommt); geblockt = von einem
  Ulmer Feldspieler aufgehalten, bevor er das Tor erreicht; vorbei inkl.
  Pfosten/Latte.
- Zuordnung zur Reihe wie bei „Gegnerschüsse“ im Reihenvergleich (Reihe auf
  dem Feld beim Gegnerschuss; einzelnes Gegentor: Reihe zur Torzeit). Damit
  gilt je Reihe: Gegnerschüsse = aufs Tor + geblockt + vorbei + unbekannt;
  ein Gegentor zählt genau einmal (X → 1 erzeugt kein zweites Ereignis).
- Aufs Tor = gehalten + Gegentore. Anteil aufs Tor = aufs Tor ÷ Schüsse mit
  bekanntem Ergebnis; Blockquote = geblockt ÷ Schüsse mit bekanntem
  Ergebnis (Gegentore zählen als bekannt). /10 je 10 min Spielzeit.
- Fenwick: FA = Gegnerschüsse ohne geblockte (inkl. Gegentore und
  unbekannte), FF = eigene Schüsse ohne geblockte, FF % = FF ÷ (FF + FA).
  Reihen: alle Situationen (wie CF % im Reihenvergleich).
- Spieler: Blocks = geblockte Gegnerschüsse mit ihm als Blocker (alle
  Situationen), Blocks /10 je 10 min Spielzeit; On-Field (5 gegen 5, wie
  CF/CA): Gegner aufs Tor und FA, solange er auf dem Feld steht.
- Torhüter (wer laut Wechseln im Tor steht): Paraden = gehalten,
  Gegentore, Fangquote = Paraden ÷ (Paraden + Gegentore).
- Datenmodell: gegnerschuss `{ reiheAufFeld, ergebnis?: 'gehalten' |
  'geblockt' | 'vorbei', blocker?: spielerId }`; fehlendes Ergebnis =
  unbekannt. Alte Sicherungen bleiben gültig, das JSON hängt nicht vom
  Modus ab.

### 14. Lose Bälle und Rückeroberungen (Experiment, `loseBaelle`)
- Lose Bälle = erster Spieler einer Kette mit Start „loser Ball“ (Taste G);
  keine neue Eingabe.
- Rückeroberungen = Ballgewinne + lose Bälle (gleiche Definition wie beim
  Gegenpressing: Start Ballgewinn per Taste A oder loser Ball).
- Spielertabelle: „Lose Bälle“ direkt neben „Ballgewinne“, dazu
  „Rückeroberungen“. Reihenvergleich: lose Bälle und Rückeroberungen
  absolut und /10 (Reihe beim ersten Kontakt der Kette). Excel: Zeilen im
  Kennzahlen-Block, Spalten im Reihenvergleich.

### 15. Ballbilanz (Experiment, `ballbilanz`)
- Ballbilanz = (Ballgewinne + lose Bälle) − (Fehlpässe + Ballverluste).
  „Weggeschlagen“ (R) und Schüsse zählen nicht als Verlust. Heißt bewusst
  „Ballbilanz“, weil die Excel-Vorlage schon eine „Bilanz“ (Ballgewinn −
  Ballverlust) hat.
- Ballbilanz /10 je 10 min Spielzeit; Verluste je 10 Ballkontakte =
  (Fehlpässe + Ballverluste) ÷ Ballkontakte × 10. Grund: Wer viel am Ball
  ist (Top, Aufbauspieler), hat automatisch mehr Verluste; die Bilanz allein
  bestraft Spielmacher.
- Anzeige als eigene Tabelle „Ballsicherheit β“ (Feldspieler; alle Werte
  nebeneinander), damit die Standard-Spielertabelle unverändert bleibt.
  Excel: Zeilen Ballbilanz, Ballbilanz /10′, Verluste je 10 Kontakte im
  Kennzahlen-Block.

### 16. Schussort und Zonen (Experiment, `schussort`)
- Umrechnung: Klick (x, y in %) → Meter (x·Länge, y·Breite). Greift das
  schießende Team nach links an (Ulm laut `game.richtung`, der Gegner
  umgekehrt), wird um 180° gedreht, damit links/rechts vom Tor stimmen.
  Danach: tiefe = Abstand vor der Torlinie (negativ = hinter dem Tor),
  seite = Abstand zur Mittelachse (+ = rechts aus Sicht des Schützen),
  Distanz = Abstand zur Mitte der Torlinie, Winkel zur Mittelachse.
- Zonen (Konstanten `ZONEN`, Prüfung in dieser Reihenfolge):
  - Eigene Hälfte: Schuss von jenseits der Mittellinie (meist Hinweis auf
    eine vertauschte Richtung).
  - Distanz: über 12 m.
  - Slot: höchstens 7 m und seitlich höchstens die halbe Torraumbreite
    (GF 2,5 m, KF 2,25 m), vor der Torlinie.
  - Spitzer Winkel: nicht Slot, bis 12 m, ab 50° zur Mittelachse (hinter
    dem Tor immer).
  - Halbdistanz: alles Übrige bis 12 m (auch seitlich nah, aber nicht spitz).
- Gezählt werden nur Schüsse mit Ort und Richtung (= n). Reihe wie im
  Reihenvergleich (eigene: Reihe beim Schuss; Gegner: Reihe des
  Gegnerschusses bzw. beim Gegentor).

### 17. Schussarten (Experiment, `schussartAuto`)
Nur aus vorhandenen Daten, keine Eingabe; Zeitfenster in `KZ`, Zeiten ohne
O-Unterbrechungen. Mehrfach möglich (z. B. Konter + Direktschuss).
- Eigene Schüsse:
  - Direktschuss: der Schütze hat einen Pass erhalten (mindestens zwei
    Spieler in der Kette), Schuss ≤ 1,0 s nach seinem Ballkontakt. Grobe
    Näherung: beruht auf zwei Tastendrücken mit Reaktionszeit.
  - Abpraller / zweite Chance: Schuss ≤ 3 s nach einem vorigen eigenen
    Schuss, der gehalten oder geblockt wurde, oder die Kette beginnt ≤ 3 s
    nach einem eigenen Schuss (gehalten, geblockt oder vorbei) und der
    Schuss fällt ≤ 5 s nach Kettenbeginn (`KZ.ABPRALLER_SCHUSS_S`). Kommt
    der Schuss später, ist er kein Abpraller und – weil die Kette als
    zweite Chance vom Konter ausgenommen bleibt – „aus dem Spielaufbau“
    (sofern keine andere Art zutrifft). Festlegung 17.11.2026: eine lange
    Kette nach dem Abpraller ist ein neuer Angriff, keine zweite Chance.
  - Konter: wie „eigener Konter“ (Start Ballgewinn per A oder loser Ball,
    Schuss ≤ 10 s nach Kettenbeginn, keine zweite Chance).
  - Nach Bully: Kette mit Start Bully, Schuss ≤ 5 s nach Kettenbeginn.
  - Fernschuss: Zone Distanz (nur mit Schussort).
  - sonst „aus dem Spielaufbau“. Tore nur aus Durchgang 1 (ohne Kette):
    nur Fernschuss ableitbar, sonst „nicht erfasst“.
- Gegnerschüsse: Abpraller (≤ 3 s nach einem vorigen Gegnerschuss),
  nach unserem Ballverlust (wie „Konter gegen uns“), Fernschuss, sonst
  „aus dem Spielaufbau“.
- Tabelle: Schussart × Anzahl, Anteil, aufs Tor, Tore, für uns und den
  Gegner; die Zeilen addieren sich nicht zur Summe.

### 18. Paradenarten (Experiment, `paradenAuto`)
- Gehaltene Gegnerschüsse (unser Torwart): das erste passende Ereignis
  ≤ 4 s danach (`KZ.PARADE_S`) entscheidet:
  - eigene Kette mit Start Torwart → gefangen / kontrolliert, aber nur wenn
    der Start bestätigt ist (`startVorauswahl` = false) oder der Torwart
    erster Spieler der Kette ist; nur vorausgewählter Torwart-Start mit
    Feldspieler als erstem Kontakt → „unbekannt (Torwart nur
    vorausgewählt)“, getrennt gezählt;
  - eigene Kette mit Start loser Ball oder Ballgewinn → Abpraller, von uns
    gesichert;
  - weiterer Gegnerschuss ohne eigene Kette dazwischen → Abpraller, Gegner
    am Ball;
  - Bully (Durchgang 1), Kette mit Start Bully/Freischlag oder Beginn
    einer Unterbrechung → ins Aus / Unterbrechung;
  - sonst unbekannt.
- Nur wo Durchgang 2 erfasst ist: je Drittel von der ersten bis zur
  letzten Kette; sonst „nicht erfasst“.
- Unsere gehaltenen Schüsse (Gegnertorwart): nur „Abpraller, von uns
  gesichert“ (eigene Kette mit Start loser Ball/Ballgewinn ≤ 4 s, vor
  einem Gegnerschuss), sonst „sonst“.
- Szenen per Klick: vom Schuss bis kurz nach dem Ereignis, das die Art
  bestimmt hat.

### Prüfwerte Heidelberg-Mannheim (27.10.2026)
- Faktoren 0,840 / 0,842 / 0,872 (erwartet ca. 0,84 / 0,84 / 0,87).
- Schüsse/Gegnerschüsse R1 12/16, R2 17/5, R3 8/22, CF % 43/77/27 %
  (wie erwartet).
- Ballbesitz nach Kettenbeginn 8,33 / 7,47 / 6,62 min (erwartet 8,3 / 7,5 /
  6,6); nach Kontakt (gewählte Definition) 8,23 / 7,33 / 6,95 min.
  Längste Kette 43,1 s (R1). Rückeroberungen ≤ 2 s: 11.
- Gegentore ≤ 20 s nach Fehlpass/Ballverlust: 3 von 5 (erwartet 3).
- Gegenpressing nach neuer Startregel 22 von 87 (vorher 23; R2 7 statt 8
  von 25, die eine Rückeroberung war ein Freischlag). Starts Torwart 9,
  davon 0 Konter.

### Prüfung Ergebnis von Gegnerschüssen (02.11.2026)
- Standard: X ohne Auswahl (danach wirkt 2 als Reihenwechsel); Excel gegen
  die Referenz unverändert (ganze Zahlen identisch, Zeiten ≤ 0,29 s),
  706 Formeln ohne Fehler; Ereignis-Blatt mit 6 Spalten.
- Experiment: Prüfwerte vom 27.10. unverändert; 46 Gegnerschüsse, davon 5
  mit Gegentor (= Tor), 41 offen zum Nachtragen.
- Testkopie mit Ergebnissen und Blockern: je Reihe und Drittel
  Gegnerschüsse = aufs Tor + geblockt + vorbei + unbekannt, FA =
  Gegnerschüsse − geblockt, Summe Blocks = geblockte mit Blocker,
  Gegentore = „Tor“ (keine Doppelzählung). Tastenfolgen bei laufendem
  Video (X → 2, X → 3 → 1, X → 1, X → Enter, X → 6 → B), Rückgängig
  Schritt für Schritt, Bearbeiten (inkl. Tor → Gegentor), Nachtragen mit K
  (überspringt Schüsse mit Gegentor) geprüft. Moduswechsel ändert das
  JSON nicht. Excel 810 Formeln ohne Fehler.

### Prüfung Update A (17.11.2026)
- Standard, Heidelberg-Mannheim: Excel gegen die Referenz unverändert
  (ganze Zahlen identisch, Zeiten ≤ 0,29 s, /10′ ≤ 0,005), Passmatrix
  unverändert (Gesamtmatrix identisch), 706 Formeln ohne Fehler.
  Experiment: Prüfwerte vom 27.10. unverändert. Moduswechsel ändert das
  JSON nicht.
- Penaltys (Testkopie): VfB-Penalty mit Tor und Gegner-Penalty gehalten,
  jeweils mit Bully danach – die Unterbrechung kostet genau die Zeit bis
  zum Bully an Eiszeit (40 s bzw. 30 s); Plus/Minus, Tore und Corsi der
  Reihe unverändert, kein Schussversuch; Check „Tore D1 vs. D2“ ohne
  Meldung. P-Dialog, Bearbeiten (Tor ↔ vorbei), Löschen und Rückgängig
  ziehen das Tor korrekt mit.
- ÜZ 2 / UZ 2 (Testkopie, beide Modi): Eiszeit und Einsätze der zweiten
  Reihen richtig, ÜZ-Zeit = ÜZ + ÜZ 2, eigene Zeilen im Reihenvergleich und
  Spalten in der Schichtliste, Knöpfe erst nach dem Befüllen.
- Lose Bälle: Summe über Spieler = Ketten mit Start loser Ball (61 gesamt,
  22 im 2. Drittel), auch je Reihe; Rückeroberungen = Ballgewinne + lose
  Bälle (119). Ballbilanz und Verluste je 10 Kontakte für #10 und #22 von
  Hand nachgerechnet (9 / 1,455 bzw. 7 / 0,806).
- Markierungen: setzen (M in beiden Durchgängen), bearbeiten, löschen,
  Rückgängig, Playlist je Kategorie, CSV- und ffmpeg-Export; im Standard
  unsichtbar.
- Video: Tempo bis 4× (ab 4× stumm) und Frame-Schritt (Umschalt+Komma/Punkt,
  hält an, genau 1/fps) im Ein-Bildschirm-Modus und im Videofenster;
  Bildrate eines 25- und 30-fps-Testvideos gemessen. Reaktionsausgleich nur
  im Experiment und nur bei laufendem Video.
- Excel mit allen Testdaten: Standard 742, Experiment 862 Formeln ohne
  Fehler.

### Prüfung Update B (17.11.2026)
- Standard, Heidelberg-Mannheim: Excel Zelle für Zelle identisch mit dem
  Stand vor Update B (alle Blätter); keine Abfrage, keine neuen Spalten,
  Blätter oder Knöpfe; Moduswechsel ändert das JSON nicht.
- Experiment: alle bisherigen Zeilen und Werte unverändert (nur 2 neue
  Spielerzeilen, 6 neue Spalten im Reihenvergleich, Blätter „Schusskarten“
  und „Schüsse“); Prüfwerte vom 27.10. damit unverändert.
- Erfassung (Testvideo, Ein-Bildschirm-Modus): X → 2 → Skizze mit
  Standbild beim Schuss, Erfassungstasten wirkungslos, nach dem Klick
  zurück und weiter abgespielt; E → 1 in Durchgang 2; Esc; H; Strg+Z nimmt
  den Ort zurück; L spielt bis zum Schuss und öffnet die Skizze; Richtung
  beim Drittelbeginn (Vorschlag gewechselt).
- Umrechnung: derselbe reale Punkt im 1. Drittel (Angriff rechts) und im
  2. Drittel (links) ergibt exakt dieselbe Lage; Richtung des 1. Drittels
  nachträglich ändern spiegelt alle Punkte dieses Drittels.
- Summen (Testkopie mit Orten): Punkte auf den Karten = Schüsse mit Ort
  (38 eigene + 42 Gegner); Zonentabelle summiert sich zu allen Schüssen
  mit Ort; Filter Reihe = Reihenvergleich (eigene und Gegner je Reihe).
- Excel: öffnet ohne Fehler, 12 Bilder (6 Blöcke), Blatt „Schüsse“ mit 88
  Schüssen.
- Paradenarten an eingefügten Testszenen: alle sieben Arten richtig.
  Heidelberg-Mannheim: 9 Torwart-Starts, alle bestätigt (0 nur
  vorausgewählt); Gegnerschüsse ohne Ergebnis, daher dort keine
  Paradenarten für unseren Torwart; unsere 16 gehaltenen Schüsse:
  4 Abpraller gesichert.
- Schussarten Heidelberg-Mannheim: eigene 2 Direktschüsse, 19 Konter,
  16 Spielaufbau, 0 Abpraller, 0 nach Bully; Gegner 15 nach unserem
  Ballverlust, 3 Abpraller, 26 Spielaufbau. Nur 2 eigene Schüsse liegen
  ≤ 1,0 s nach dem Ballkontakt des Schützen (≤ 1,5 s: 9). Entscheidung
  (17.11.2026): `KZ.DIREKT_S` bleibt bei 1,0 s. (Konter/Abpraller seit
  17.11.2026 geändert, siehe unten.)

### Prüfung Konter vs. zweite Chance (17.11.2026)
- Standard: Excel Heidelberg-Mannheim Zelle für Zelle identisch mit dem
  Stand vor der Änderung.
- Experiment: Unterschiede nur in den Blättern „Umschalten“ und „Schüsse“.
- Neue Prüfwerte Heidelberg-Mannheim: eigene Konter 14 (vorher 19), je
  Reihe R1 5 (7), R2 5 (8), R3 4 (4); Ballgewinne + lose Bälle 119
  (unverändert). Starts Torwart 9, davon 0 Konter (unverändert).
- Schussarten (ohne Schussorte, also ohne Fernschuss), nach der
  Nachschärfung mit `KZ.ABPRALLER_SCHUSS_S` = 5 s: eigene 2 Direktschüsse,
  14 Konter (ursprünglich 19), 4 Abpraller / zweite Chance (ursprünglich
  0), 22 Spielaufbau (ursprünglich 21) – zusammen alle 42 eigenen Schüsse;
  Gegner unverändert (15 nach Ballverlust, 3 Abpraller, 31 Spielaufbau).
- 16 Ketten beginnen ≤ 3 s nach einem eigenen Schuss; 11 davon enden mit
  einem Schuss, 5 davon lagen bisher im 10-s-Konterfenster (20:40, 20:43,
  33:44, 1:00:19, 1:04:39 Kettenbeginn). Von den 11 Schüssen fallen 4
  ≤ 5 s nach Kettenbeginn (Abpraller: 20:42, 20:46, 33:47, 1:04:39), 7
  später (Spielaufbau, 7,4 bis 22,2 s nach Kettenbeginn).
- Excel Nachschärfung: Standard identisch; Experiment nur 7 Zellen
  „Schussart“ im Blatt „Schüsse“ (Abpraller → Spielaufbau).

### Prüfung Zusatz Update C (20.12.2026)
- Standard: Excel Heidelberg-Mannheim nach jedem Teil Zelle für Zelle
  identisch mit dem Stand `aafac0f`; Experiment (Situation „Alle“)
  ebenfalls 0 Abweichungen. Der Wechsel Standard ↔ Experiment ändert das
  JSON nicht.
- 6er-Gruppe (Testkopie mit Springer in R1, 10 Schichten mit
  unregelmäßigen Korrekturen): jeder Vorschlag = „am längsten nicht
  draußen“; Eiszeit = Summe der Schichten; Einsätze = 10 − Pausen;
  D2-Positionstasten folgen der Rotationstabelle; Korrektur aus D2 und
  Strg+Z funktionieren. HD-MA mit R1 als 6er-Gruppe: Summe der
  Besetzungen = Werte von R1 (Gesamt 20:10, CF 12, CA 16, Gegentore 2,
  14 Einsätze; ebenso je Drittel).
- Blöcke: HD-MA auf Blöcke umgerechnet (Reihe k → V k + A k): alle
  Spielerwerte identisch; V1/A1 = R1 (20:10, 12 Schüsse, 16 Gegnerschüsse,
  0:2), V2/A2 = R2 (21:21, 17, 5, 1:1), V3/A3 = R3 (23:55, 8, 22, 1:2).
  Kombinationsmatrix: Summe 1:05:27 = V-Einheiten = A-Einheiten = Zeit
  gleicher Stärke mit Reihe (3927 s), CF 37 : CA 43, Tore 2:5.
  Tastentest: A wechselt 3×, V 1× → V1-Spieler 1 Einsatz (nicht 4),
  A1 2, A2 1, A3 2 (Q + 1 bzw. 3 + E innerhalb 1 s = je ein Wechsel).
- Situationsfilter HD-MA: Zeit Alle 4231 s = gleich 3927 + ÜZ 150 + UZ 154
  + Spezial 0; Summenprobe für alle Spieler- und Reihenwerte erfüllt
  (Ausnahme Torwart-Einsätze, s. o.). ÜZ: 5 eigene Schüsse, UZ: 3
  Gegnerschüsse. Strafen-Hinweis: kein Hinweis (beide Strafen mit
  ÜZ-/UZ-Reihe); ohne den UZ-Wechsel nach der Strafe bei 14:32 Hinweis
  bei 15:40.
- Bildschirm 1366 × 768 und 1920 × 1080 geprüft.

### Prüfung Update C (20.12.2026)
- Standard: Excel Heidelberg-Mannheim nach jedem Teil Zelle für Zelle
  identisch mit dem Stand `88d0cd7` (6 Blätter, keine neuen Reiter,
  Blätter oder Grafiken). Experiment: bestehende Blätter 0 Abweichungen,
  neu nur das Blatt „Grafiken“.
- Spielverlauf: Endstand der Linien = CF/CA (alle 42:46, gleich 37:43,
  ÜZ 5:0, UZ 0:3, 2. Drittel 13:12); 7 Tormarken.
- Schicht-Zeitleiste: Eiszeit und Einsätze je Spieler = Spielertabelle
  (alle, gleich, ÜZ; Gesamt und 1. Drittel); Punktwolke = Schichtverlauf
  (43 Schichten, CF/CA 42/46).
- Ballbesitz-Fluss: 153 Ketten; Enden = Spielertabelle (Fehlpass 50,
  Ballverlust 37, Tor 2, gehalten 16, geblockt 16, vorbei 8;
  Ballgewinne 58); Summe über die Reihen = alle Ketten.
- Duo-Matrix: 34 Paare, jede Zelle = Duo-Tabelle (CF:CA, Zeit, Pässe).
- Torwart (Testkopie mit Ergebnissen und Orten): Paraden/Gegentore/
  Fangquote = Tabelle „Torhüter“ (23/5/82 %; gleich 20/5/80 %;
  2. Drittel 5/1/83 %), Zonensumme = Schüsse aufs Tor mit Ort (28).
- Steckbrief: alle Kacheln eines Feldspielers = seine Zeile in der
  Spielertabelle; Test-PDF (Edge) mit
  3 Spielern = 3 A4-Hochseiten, „Alle drucken“ = 14 Seiten.
- Saison: nur HD-MA = Einzelauswertung (alle Spieler- und Reihenwerte,
  Spielzeile 2:5, 42:46); HD-MA zweimal (Kopie mit geänderter Spiel-ID)
  = alle Summen genau doppelt, Quoten gleich. Aktuelles Spiel (HD-MA,
  80 KB) im localStorage nach Berechnung mit einer defekten Datei (kein
  JSON), einer Sicherung mit fehlerhaftem Ereignis und einem provozierten
  Fehler mitten in der Rechnung byte-gleich; während des Tauschs kein
  einziger Schreibzugriff, auch wenn Speichern/Rendern aufgerufen wird.
  Export/Import verlustfrei; Speicherfehler (voll, IndexedDB gesperrt)
  werden gemeldet; Spielerzuordnung „gleicher Spieler wie …“ führt zwei
  Einträge zusammen.
- Highlights: ohne Orte „nicht erfasst (Schussorte)“ bei Slot und
  Paraden; Tor-Szene 7 s / 4 s (sonst 7 s / 3 s). Beide .bat an einem
  30-s-Testvideo mit ffmpeg 9.0.2 ausgeführt: 3 gewählte Szenen (eine
  abgewählt) → 15 s, 1920 × 1080 bzw. 1080 × 1920 mit Ton; 9:16 auch mit
  Video ohne Ton.
- Bildschirm 1366 × 768 und 1920 × 1080, beide Bildschirm-Modi; der
  Moduswechsel ändert das JSON nicht.

## Bekannte Grenzen
- Gleichzeitige Strafen (4 gegen 4) und angezeigte Strafen werden nicht
  gesondert erfasst; maßgeblich ist die gesetzte Reihe (ÜZ/UZ/1–3).
- Spielzeit ist geschätzt (Faktor je Drittel = Drittellänge ÷
  Netto-Videozeit); Stillstand bei Ball im Aus wird gleichmäßig verteilt
  angenommen. Exakt erst mit Spieluhr.
- Ergebnis der Gegnerschüsse: im Standardmodus nicht erfasst (kein Fenwick
  und kein „aufs Tor %“ für den Gegner). Im Experimentmodus erfassbar
  (inkl. Nachtragen); Quoten zählen nur Schüsse mit bekanntem Ergebnis, FA
  enthält auch unbekannte.
- Schussort: Klick in Kamerasicht ohne Perspektivkorrektur – bei einer
  seitlich hohen Kamera sind Tiefe und Distanz an der fernen Bande nur
  ungefähr. Ohne Angriffsrichtung keine Lage und keine Zone.
- Situationsfilter: Die Situation kommt allein aus der gesetzten Reihe;
  steht nach einer Strafe nicht die ÜZ-/UZ-Reihe auf dem Feld, zählt die
  Zeit als gleiche Stärke (Plausibilitätscheck weist darauf hin). Wechsel
  im Blockmodell (V + A) gelten immer als gleiche Stärke.
- Blockmodell: Ein Spieler kann in einer V- und einer A-Einheit stehen
  (rot markiert, nur Hinweis); steht er dann doppelt auf dem Feld, zählen
  seine Werte einmal.
- Schussarten: Direktschuss ist eine grobe Näherung (zwei Tastendrücke).
  Zweite Chance nur über das 3-s-Fenster nach dem eigenen Schuss: ein
  loser Ball, der später als 3 s nach dem Schuss gesichert wird, kann
  weiterhin als Konter zählen.

- Saison: Die Saisondaten liegen nur im Browser (IndexedDB) – Browserdaten
  löschen entfernt sie; deshalb regelmäßig „Saison exportieren“. Die
  Spielerzuordnung über Spiele ist eine Heuristik (Kader-ID, Nummer +
  Name); Unklares muss von Hand bestätigt werden.
- Highlights 9:16: immer das ganze Bild mittig; ein Ausschnitt, der dem
  Schussort folgt, ist nicht umgesetzt (siehe „Später“).

## Datenmodell (Vorschlag)
- game: { id, datum, gegner, modus, video: { name, size, duration },
  kader[], reihen[], bericht?, richtung?, schussortAbfrage?, feld?,
  reihenmodell?, einheiten? }
  - reihen['1' | '2' | '3']: zusätzlich mitglieder[] (6er-Gruppe: die 5
    Positionsspieler + Springer) und rotation { <draußen-Id>: { <pos>: id } }
    (nur von der Vorbelegung abweichende Zeilen)
  - reihenmodell: 'bloecke' (fehlt = Reihen); einheiten: { v: [{ key: 'V1',
    name, slots: [{ pos, id }] }], a: [...] } (je Art 1–3)
  - richtung (Experiment): { '1' | '2' | '3' | 'V': 'rechts' | 'links' } –
    Angriffsrichtung von Ulm in Kamerasicht je Drittel
  - schussortAbfrage (Experiment): 'tore' | 'eigene' | 'alle' (fehlt = aus)
  - feld (Experiment): { GF?: { laenge?, breite? }, KF?: … } – nur
    Abweichungen von der Vorgabe
  - bericht (Saisonmanager): { spielId, heimTeam, gastTeam, unser, datum,
    ergebnis, tore: [{ periode, zeit, team, schuetze, vorlage, stand }],
    strafen: [{ periode, zeit, team, nummer, art, grund }], timeouts[] }
- events[]: jedes Ereignis mit { id, typ, time, ...typabhängige Felder }
  - wechsel: { reihe, spieler[], draussen?, einheiten?, gewechselt? } bzw.
    einzelwechsel: { raus, rein } – draussen: 6er-Gruppe, wer in dieser
    Schicht draußen sitzt; Blockmodell: reihe 'B', einheiten { v: 'V1',
    a: 'A2' }, gewechselt ['v' | 'a']
  - gegnerschuss: { reiheAufFeld, ergebnis?: gehalten | geblockt | vorbei,
    blocker?: spielerId, ort?: { x, y } } (Ergebnis/Blocker/Ort optional,
    Experiment)
  - tor / gegentor: { aufDemFeld[], schuetze?, vorlage?, ort? } (Schütze/
    Vorlage bei Ulmer Toren, vorgeschlagen aus dem Spielbericht; ort nur
    bei Gegentoren ohne Gegnerschuss ±3 s bzw. Toren ohne Kette)
  - bully: { spieler, gewonnen }
  - strafe: { team, spieler, dauer }
  - penalty: { team: ulm | gegner, schuetze?, torwart?, ergebnis: tor |
    gehalten | vorbei } – dazu unterbrechung mit grund penalty und bei Tor
    ein tor/gegentor mit { penalty: true, penaltyId, aufDemFeld: [] }
  - markierung: { kategorie?, notiz?, vorlauf?, nachlauf? } (Experiment,
    zählt in keiner Statistik)
  - drittel: { nummer, beginn|ende }
  - unterbrechung: { art: beginn|ende, grund: timeoutVfb | timeoutGegner |
    verletzung | sonstiges | penalty }
  - aufstellung: { drittel, reihen: { <Reihe>: { slots: [{ pos, id }],
    bully, ohneTorwart, mitglieder?, rotation? } }, einheiten? } –
    Besetzung ab Drittelbeginn (einheiten im Blockmodell wie game.einheiten)
  - ballbesitz: { start (ballgewinn | bully | freischlag | torwart |
    loserBall | unbekannt), startVorauswahl, kette: [{ spieler, time }],
    ende, schussErgebnis?, tStart, tEnde, ort?: { x, y } }
  - ort (Experiment): Klick in Kamerasicht, 0–100 (x links → rechts,
    y oben → unten); Lage, Distanz, Zone werden nur berechnet
- Auf-dem-Feld-Stand zu Zeit t wird immer aus allen Wechselereignissen
  ≤ t berechnet (nicht als Zustand gespeichert), damit Zurückspulen und
  nachträgliche Korrekturen konsistent bleiben.
- Gültige Reihenbesetzung zu Zeit t = letztes `aufstellung`-Ereignis ≤ t,
  sonst die Reihen aus dem Setup.
- Reihen-Schlüssel: 1, 2, 3, UEZ, UEZ2, UZ, UZ2, SPEZ (UEZ2/UZ2 optional;
  ältere Sicherungen bekommen sie leer ergänzt, die Ereignisse bleiben
  unverändert); B = Wechsel im Blockmodell; Einheiten V1–V3, A1–A3.
  Alle neuen Felder sind optional: Alte Spiele laden unverändert.

## Später, nicht in Version 1
Geplante Erweiterungen (aus dem Team-Feedback vom 16.11.2026, noch nicht
umgesetzt):
- Ballgewinn-Vorarbeit: zweiter Spieler, der den Ballgewinn erzwingt (Druck,
  Zustellen), als optionale Angabe zur Kette.
- Passblock/Abwehraktion ohne Ballkontrolle als eigene Defensivaktion pro
  Spieler (z. B. Pass abgefälscht, ohne dass ein eigener Ballbesitz folgt).
- Manuelle Schuss-Tags (Alleingang, verdeckt/abgelenkt) zusätzlich zu den
  automatischen Schussarten.
- Zusatzabfragen pro Spiel einzeln abschaltbar; im Spiel speichern, welche
  aktiv waren, damit „nicht erfasst“ als „–“ statt 0 erscheint (für den
  Schussort umgesetzt: Abfrage-Stufe pro Spiel).
- Reihenmodelle (aus dem Zusatz zu Update C zurückgestellt): 7er-Gruppen
  (zwei Spieler draußen), Rotation in Block-Einheiten, Reihenmodell pro
  Drittel wechseln.
- Torwart raus / 6 gegen 5 als eigene Situation (eine Taste), damit
  Spiele mit leerem Tor sauber getrennt werden.
- Ort von Ballverlust und Ballgewinn per Feldskizze (ersetzt die geplante
  Fehlpass-Zone per Zusatztaste).
- Torbild 1–9 bei Toren (wo der Ball ins Tor ging).
- Standards: Freischlag-Ort und daraus entstehende Chancen.
- Trainer-Bewertung nach dem Spiel (kurze Noten/Kommentare je Spieler).
- Expected Goals (xG), sobald genug Schüsse mit Ort vorliegen (ab ca.
  300).
- Live-Tagging von Durchgang 1 an der Bande (Tablet), Abgleich mit dem
  Video über das erste Bully.
- Spieluhr per Texterkennung (OCR) aus dem Video statt geschätzter
  Spielzeit.
- Gegner-Scouting-Modus (Gegnerreihen und -spieler auswerten).
- Highlights 9:16 mit Ausschnitt, der horizontal dem Schussort folgt
  (mit ffmpeg nicht robust; zurückgestellt aus Update C).

Erledigt mit Update C (20.12.2026, Experiment): Vergleich mehrerer Spiele /
Saisonwerte (Saisonansicht).

Erledigt mit Update B (17.11.2026, Experiment): Schussort per Feldskizze
mit Angriffsrichtung pro Drittel, Schusskarten, automatische Schuss- und
Paradenarten.

Weitere Ideen:
- Szenenort (z. B. Ballverlust, Ballgewinn) per Klick auf die Feldskizze
- Tastenbelegung im Tool anpassbar
