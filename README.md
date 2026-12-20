# VfB Ulm Video-Tagger

Ein Werkzeug zur Videoanalyse von Floorballspielen (Großfeld und Kleinfeld), entwickelt für
VfB Ulm Floorball. Du schaust das Spielvideo auf einem Bildschirm und erfasst auf dem anderen
(oder beides in einem Fenster) per Tastatur, was passiert: Reihenwechsel, Schüsse, Tore, Strafen, Bullys und jede Ballbesitzkette
(wer passt zu wem). Daraus rechnet das Tool automatisch Eiszeiten, Passquoten, Passmatrix und
Passnetzwerk und – im Experimentmodus – Corsi, Ballbesitzzeit, Konter, Schichtverlauf und vieles
mehr. Dort lässt sich auch jede Zahl anklicken und spielt die passenden Szenen ab.

**Direkt im Browser öffnen:** https://chrilo2001.github.io/vfb-ulm-videotagger/

Es wird nichts installiert und nichts hochgeladen. Video und Daten bleiben auf deinem Rechner.

---

## Inhalt

- [Voraussetzungen](#voraussetzungen)
- [Schnellstart](#schnellstart)
- [Ein-Bildschirm-Modus](#ein-bildschirm-modus)
- [Standard- und Experimentmodus](#standard--und-experimentmodus)
- [Setup vor dem Spiel](#setup-vor-dem-spiel)
- [Durchgang 1: Spielgerüst](#durchgang-1-spielgerüst)
- [6er-Reihen](#6er-reihen)
- [Blöcke (Verteidigung/Angriff getrennt)](#blöcke-verteidigungangriff-getrennt)
- [Durchgang 2: Ballbesitzketten](#durchgang-2-ballbesitzketten)
- [Schussort und Schusskarte (β)](#schussort-und-schusskarte-β)
- [Tasten auf einen Blick](#tasten-auf-einen-blick)
- [Auswertung](#auswertung)
- [Nur gleiche Stärke auswerten](#nur-gleiche-stärke-auswerten)
- [Szenen abspielen und Clips exportieren](#szenen-abspielen-und-clips-exportieren)
- [Grafiken (β)](#grafiken-β)
- [Spieler-Steckbrief (β)](#spieler-steckbrief-β)
- [Saison (β)](#saison-β)
- [Highlights für Social Media (β)](#highlights-für-social-media-β)
- [Export und Sicherung](#export-und-sicherung)
- [Regeln für saubere Daten](#regeln-für-saubere-daten)
- [Datenschutz](#datenschutz)
- [Bekannte Grenzen](#bekannte-grenzen)
- [Lokal nutzen und weiterentwickeln](#lokal-nutzen-und-weiterentwickeln)

---

## Voraussetzungen

- **Google Chrome** (andere Browser sind nicht getestet)
- **Ein Video pro Spiel** als MP4 mit H.264. Kameraabschnitte vorher zusammenschneiden,
  Vor- und Nachlauf sowie Drittelpausen am besten entfernen. H.265/HEVC läuft in Chrome nicht
  zuverlässig.
- **Zwei Bildschirme** empfohlen: Video auf dem einen, Erfassung auf dem anderen. Ein Bildschirm
  geht auch (Ein-Bildschirm-Modus), z. B. am Laptop.
- Für den Clip-Export optional: [ffmpeg](https://ffmpeg.org/download.html)

Ob ein Video funktioniert, prüfst du am schnellsten, indem du es in ein leeres Chrome-Fenster ziehst.

## Schnellstart

1. Tool öffnen (Link oben oder lokal `videotagger.html`).
2. **Setup:** Spiel anlegen, Video auswählen, Kader und Reihen eintragen (oder aus dem
   Saisonmanager laden), Spielsystem wählen.
3. **„Videofenster öffnen“** klicken, das Fenster auf den zweiten Bildschirm ziehen,
   Doppelklick für Vollbild. Nur ein Bildschirm: oben rechts „Ein Bildschirm“ wählen.
4. **Durchgang 1** bei 1,25- bis 1,5-facher Geschwindigkeit: Drittel, Wechsel, Tore, Strafen,
   Bullys, Gegnerschüsse.
5. **Durchgang 2** bei normaler Geschwindigkeit: alle eigenen Ballbesitzketten.
6. **Auswertung** ansehen, Excel exportieren, JSON-Sicherung speichern.

Ein komplettes Großfeldspiel dauert in beiden Durchgängen zusammen etwa 3 Stunden.

## Ein-Bildschirm-Modus

Oben rechts zwischen **„Zwei Bildschirme“** und **„Ein Bildschirm“** umschalten (wird pro Rechner
gemerkt). Im Ein-Bildschirm-Modus liegt das Video im selben Fenster links (bzw. oben bei einem
schmalen Fenster), die Erfassung kompakt daneben. Die Ereignisliste klappt über „Liste ▸“ von
rechts aus. Funktioniert ab 1366 × 768 ohne Scrollen.

- **`Z`** (oder Doppelklick aufs Video): Theatermodus – Video fast im ganzen Fenster, unten eine
  schmale Leiste mit Reihe, laufender Kette und letzter Aktion. Alle Tasten wirken weiter.
  Nochmal `Z` zurück. Für noch mehr Fläche: F11.
- Umschalten geht jederzeit, auch mitten in einer Kette: Position, Tempo und Abspielen bleiben
  erhalten, es geht nichts verloren, und das Video muss nicht neu gewählt werden.

## Standard- und Experimentmodus

Oben rechts **„Standard“ / „Experiment“** (Standard ist voreingestellt, pro Rechner gemerkt).

- **Standard** enthält genau die Funktionen, die in echten Analysen geprüft sind, mit denselben
  Zahlen wie bisher.
- **Experiment** zeigt zusätzlich neue, noch nicht im Echtbetrieb getestete Funktionen. Sie sind
  mit **β** gekennzeichnet, oben steht „β Experiment“. Die Excel-Datei heißt dann
  `…_Auswertung_experiment.xlsx` und trägt in jedem Blatt einen Hinweis.
- Die Spieldaten und die JSON-Sicherung sind in beiden Modi gleich. Umschalten ändert nur, was
  angezeigt und berechnet wird.

Zurzeit experimentell: Erweiterte Kennzahlen, geschätzte Spielzeit (Drittellänge), automatische
Tor-Pause, Szenen per Klick und Clip-Export, Stichprobe n, Kennzahlen im Excel, Ergebnis und Blocker
bei Gegnerschüssen, lose Bälle, Ballsicherheit, Szenen markieren, Reaktionsausgleich, Schussort mit
Schusskarten, automatische Schuss- und Paradenarten, Auswertungen zu 6er-Reihen und Blöcken
(Besetzungen, Kombinationsmatrix), Situationsfilter. Neue Funktionen kommen immer zuerst in den
Experimentmodus. Die Erfassung von 6er-Reihen und Blöcken gehört zum Standard.

## Setup vor dem Spiel

- **Spielinfo:** Datum, Gegner, Heim/Auswärts, Modus GF oder KF
- **Drittellänge und Verlängerung** (β Experiment): für die geschätzte Spielzeit (siehe Auswertung)
- **Kader:** Name, Rückennummer, Position, Torwart separat. „Torwart bei Spielbeginn“ nicht
  vergessen.
- **Spielsystem (Formation):** Vorlagen GF 2-2-1 mit Top, GF 2-1-2, KF 1-2, KF 1-1-1.
  Positionsnamen sind umbenennbar. Die Formation bestimmt die Anordnung der Spielerbuttons, die
  Tasten in Durchgang 2 und das Passnetzwerk.
- **Reihen:** Spieler den Positionen zuordnen, pro Reihe einen Bullyspieler festlegen. Dazu die
  Sonderreihen Überzahl, Unterzahl und Spezial (z. B. ohne Torwart).
- **Reihenmodell:** „Reihen“ (wie bisher) oder „Blöcke (V/A getrennt)“; Reihe 1–3 können
  außerdem 6er-Gruppen sein. Siehe die beiden Abschnitte unten.
- Kader und Reihen lassen sich als Vorlage speichern und im nächsten Spiel laden (mit
  Reihenmodell, Einheiten, 6er-Gruppen und Rotationstabellen).
- **Schussort** (β Experiment): „Schussort abfragen“ (aus / nur Tore / alle eigenen Schüsse /
  alle Schüsse), Feldmaße (Vorgabe GF 40 × 20 m, KF 28 × 16 m; für kleinere Hallen anpassen) und
  die Angriffsrichtung je Drittel. Stufe und Feldmaße werden mit der Vorlage gespeichert.

### Spielbericht aus dem Saisonmanager (optional)

Mit Link oder Spiel-ID übernimmt das Tool Spielinfo, Kader (Abgleich per Rückennummer) sowie
Tore und Strafen als Referenz. Damit prüft die Auswertung, ob alle Tore und Strafen erfasst sind,
und bei einem Ulmer Tor werden Schütze und Vorlage vorgeschlagen.

Weil die Saisonmanager-Schnittstelle direkte Abrufe nicht erlaubt, gibt es einen Ausweichweg,
der im Tool erklärt ist: Spielbericht in Chrome öffnen → F12 → Reiter „Netzwerk“ → Filter
`games` → F5 → Rechtsklick auf `<ID>.json` → Kopieren → Antwort kopieren → im Tool einfügen.

## Durchgang 1: Spielgerüst

Ziel: Wer stand wann auf dem Feld, und was waren die großen Ereignisse.

- **Drittel:** `D` beim Anpfiff öffnet den Dialog „Besetzung für dieses Drittel“
  (vorausgefüllt, Enter übernimmt). Hier trägst du Aushelfer ein, wenn jemand in zwei Reihen
  spielt. `D` am Drittelende beendet das Drittel. **Erst `D`, dann die Reihe drücken.**
- **Reihenwechsel:** `1` `2` `3`, Überzahl `4`, Unterzahl `5`, Spezial `6`, zweite Überzahl
  `7` (ÜZ 2), zweite Unterzahl `8` (UZ 2). ÜZ 2 und UZ 2 legst du bei Bedarf im Setup über
  „+ zweite ÜZ-/UZ-Reihe“ an; erst dann sind Knopf und Taste aktiv. In der Auswertung erscheinen
  sie als eigene Zeilen, alle Über-/Unterzahl-Werte fassen beide Reihen zusammen. Einzelne
  Spieler tauschen: Rechtsklick auf den Spielerbutton.
- **Gegnerschuss** `X` (jeder Schussversuch, auch geblockt oder vorbei), **Gegentor** `H`,
  **Tor** `J`. Bei Toren speichert das Tool, wer auf dem Feld stand (Plus/Minus).
- **Ergebnis des Gegnerschusses** (β, nur im Experimentmodus): nach `X` erscheint eine Auswahl,
  das Video läuft weiter. `2` gehalten · `3` geblockt · `4` vorbei (auch Pfosten/Latte) · `1` Tor
  (wird direkt zum Gegentor) · `Enter`/`Esc` unbekannt. Nach `3` den Blocker per Positionstaste
  wählen (wie in Durchgang 2, `0` = anderer Spieler, `Enter` = unbekannt). Solange die Auswahl
  offen ist, wechseln Ziffern keine Reihe.
- **Nachtragen** (β): `K` springt zum nächsten Gegnerschuss ohne Ergebnis und öffnet die Auswahl,
  danach geht es automatisch weiter („noch x von y offen“). So lassen sich ältere Spiele in
  wenigen Minuten ergänzen.
- **Bully** gewonnen `B` / verloren `N`, **Strafe** `P`.
- **Penalty** (Strafschuss): ebenfalls über `P`, im Dialog Art „Penalty“ wählen. Angaben: für wen,
  Schütze, Torwart (bei Gegner-Penalty unser Torwart, vorbelegt), Ergebnis Tor / gehalten /
  vorbei. Das Tool startet automatisch eine Unterbrechung „PENALTY“ (keine Eiszeit), die beim
  nächsten Bully (`B`/`N`) endet, und legt bei Tor das Tor bzw. Gegentor an. Penalty-Tore zählen
  für den Spielstand, aber nicht für Plus/Minus, Corsi und die Reihe auf dem Feld.
- **Szene markieren** `M` (β, nur im Experimentmodus): in beiden Durchgängen, ohne Dialog, das
  Video läuft weiter. Kategorie (Lehrszene, Social Media, Tor/Chance, Sonstiges) und Notiz später
  in der Ereignisliste.
- **Unterbrechung** `O` (Timeout, Verletzung, Sonstiges), nochmal `O` beendet sie. Die Zeit
  zählt nicht als Eiszeit. Im Experimentmodus (β) zieht das Tool die Zeit zwischen Tor und
  Anspiel zusätzlich automatisch ab.

## 6er-Reihen

Manche Reihen haben sechs Spieler für fünf Positionen: Einer sitzt pro Wechsel draußen.

- **Setup:** In Reihe 1–3 die Zeile „6.“ mit dem sechsten Spieler füllen. Darunter erscheint die
  Rotationstabelle „wenn X draußen → Besetzung“. Vorbelegt übernimmt der sechste Spieler die
  Position dessen, der draußen sitzt; jede Zeile lässt sich per Klick ändern (✎ = geändert).
  Das geht auch in der Besetzung pro Drittel.
- **Erfassen:** Die Reihentaste wie immer drücken. Das Tool schlägt vor, wer draußen sitzt (wer am
  längsten nicht draußen war) und zeigt „Reihe 1 (ohne #10)“. Stimmt das, ist nichts weiter zu
  tun. Sonst dieselbe Taste innerhalb von 5 Sekunden (echte Zeit) nochmal drücken = nächster
  Kandidat, oder in der Leiste auf den richtigen Spieler klicken. Das Video läuft weiter.
- **Korrigieren:** in der Ereignisliste (Feld „Draußen (Rotation)“) oder per Einzelwechsel. In
  Durchgang 2 fällt es auf, wenn ein Spieler am Ball ist, der laut Tool draußen sitzt: Dann bietet
  die Leiste „Rotation korrigieren“ an.
- **Auswertung (β):** Tabelle „6er-Gruppen: Besetzungen“ – welche 5er-Kombination am besten
  funktioniert (Eiszeit, Einsätze, CF, CA, CF %, Tore, Gegentore, Pass %), dazu die Spalte
  „Pausen in der Rotation“. Wer draußen sitzt, hat in dieser Schicht keinen Einsatz.

## Blöcke (Verteidigung/Angriff getrennt)

Für Teams, bei denen Verteidiger und Stürmer unabhängig wechseln.

- **Setup:** Reihenmodell „Blöcke (V/A getrennt)“ wählen (geht nur, solange noch keine Wechsel
  erfasst sind). Dann Verteidigungs-Einheiten V1–V3 (GF: LV + RV, KF: D) und Angriffs-Einheiten
  A1–A3 (GF: LF + RF + TOP, KF: LF + RF) besetzen, auf Wunsch mit Namen. Überzahl, Unterzahl und
  Spezial bleiben komplette Reihen (`4`–`8`).
- **Erfassen:** `1` `2` `3` = Angriff A1–A3, `Q` `W` `E` = Verteidigung V1–V3 (Zahlen = Angriff,
  Buchstaben darunter = Verteidigung). Eine Taste wechselt nur ihre Einheit; beide Tasten
  innerhalb von 1 Sekunde = ein gemeinsamer Wechsel. Die Kopfzeile zeigt z. B. „V2 + A3“. Nach
  Über-/Unterzahl reicht eine Taste: Für die andere Einheit nimmt das Tool die zuletzt
  eingesetzte.
- **Einsätze pro Einheit:** Wer auf dem Feld bleibt, während die andere Einheit wechselt, behält
  seinen Einsatz. Wechselt der Angriff dreimal und die Verteidigung einmal, haben die Verteidiger
  zwei Einsätze, nicht vier.
- **Auswertung:** Reihenvergleich mit Zeilen V1, V2, … und A1, A2, … (beide zeigen dieselbe Zeit
  aus zwei Sichten; „Gesamt“ zählt nur die V-Einheiten und die Sonderreihen). Im
  Experimentmodus (β) die **Kombinationsmatrix** Verteidigung × Angriff mit Zeit, CF %,
  Tore:Gegentore und Plus/Minus (Klick spielt die Szenen) sowie Filter nach Einheit in
  Passmatrix, Passnetzwerk und Schusskarte. Im Excel stehen die Einheiten im Reihenvergleich und
  in der Schichtliste, im Experimentmodus gibt es das Blatt „Kombinationen“.

## Durchgang 2: Ballbesitzketten

Das Tool weiß aus Durchgang 1, welche Spieler gerade auf dem Feld stehen, und zeigt deren
Buttons. Du erfasst nur noch den Ball.

1. **Start (optional):** `A` Ballgewinn · `S` Bully · `D` Freischlag · `F` Torwart · `G` loser Ball.
   Ohne Starttaste wählt das Tool nach einem Bully „Bully“, nach einem Gegnerschuss „Torwart“,
   sonst „unbekannt“. Ein Ballgewinn zählt nur mit gedrückter Taste `A`.
2. **Jeder Ballkontakt:** Spieler per Positionstaste (`1`–`5`, Torwart `6`, anderer Spieler `0`).
   Erst drücken, wenn der Ball wirklich angekommen ist.
3. **Ende (Pflicht):** `Q` Fehlpass · `W` Ballverlust · `E` Schuss (danach `1` Tor,
   `2` gehalten, `3` geblockt, `4` vorbei) · `R` weggeschlagen · `T` Unterbrechung.

Beispiel: Ballgewinn durch den linken Verteidiger, über Flügel und Top zum Schuss auf das Tor:
`A` `1` `3` `5` `4` `E` `2`

## Schussort und Schusskarte (β)

Nur im Experimentmodus. Im Setup die Stufe „Schussort abfragen“ wählen.

1. **Angriffsrichtung pro Drittel:** Beim Drittelbeginn (`D`) fragt der Besetzungsdialog, wohin
   der VfB *in der Kamera* angreift (`←` `→`, Vorschlag: gewechselt gegenüber dem vorigen
   Drittel). Korrigieren geht jederzeit im Setup, am Drittel-Ereignis (✎) oder direkt in der
   Skizze – alle Schusskarten stimmen danach sofort.
2. **Klick auf die Skizze:** Nach einem Schuss erscheint eine Feldskizze, so wie die Kamera das
   Feld zeigt. Das Video springt auf den Schuss und steht. Klick auf den Ort, danach läuft das
   Video an der alten Stelle weiter. `Esc` = Ort unbekannt. Solange die Skizze offen ist, wirken
   die Erfassungstasten nicht (`←` `→` spulen).
   - eigene Schüsse: in Durchgang 2 nach `E` und dem Ergebnis
   - Gegnerschüsse: in Durchgang 1 nach `X` und dem Ergebnis (bei geblockt nach dem Blocker),
     Gegentore nach `H`
   - Tore aus Durchgang 1 (`J`) bekommen den Ort aus der Kette in Durchgang 2
3. **Nachtragen:** `L` (beide Durchgänge) springt 3 s vor den nächsten Schuss ohne Ort, spielt bis
   zum Schuss und öffnet die Skizze; Filter eigene / Gegner / alle, Anzeige „noch x von y offen“.
   In der Ereignisliste öffnet ◌ bzw. ⌖ an jedem Schuss die Skizze zum Setzen oder Ändern.
   `Strg+Z` macht einen gesetzten Ort rückgängig.

In der Auswertung zeigt der Unterreiter **„Schusskarte β“** zwei Halbfelder: unsere Schüsse aufs
gegnerische Tor und die Gegnerschüsse aufs eigene Tor, beide mit dem Tor oben. Tor = Stern,
gehalten = Kreis, geblockt = Dreieck, vorbei = Kreuz. Filter: Reihe, Spieler, Drittel, Situation,
Ergebnis. Klick auf einen Punkt spielt die Szene; einen Rahmen um mehrere Punkte ziehen spielt
alle. Darunter: Schüsse je Zone (Slot, Halbdistanz, spitzer Winkel, Distanz, eigene Hälfte),
**Schussarten** (Direktschuss, Abpraller, Konter, nach Bully, Fernschuss, Spielaufbau) und
**Paradenarten** (gefangen, Abpraller gesichert, Abpraller beim Gegner, ins Aus) – beides
automatisch aus den erfassten Daten, ohne zusätzliche Eingabe. Im Reihenvergleich und in der
Spielertabelle kommen Slot-Anteil und Ø Schussdistanz dazu.

## Tasten auf einen Blick

| Bereich | Tasten |
|---|---|
| Video | Leertaste Play/Pause · `←` `→` 2 s · Umschalt + `←` `→` 10 s · `,` `.` Tempo (0,5× bis 4×) · Umschalt + `,` `.` ein Frame zurück/vor |
| Durchgang 1 | `D` Drittel · `1`–`6` Reihen · `7` ÜZ 2 · `8` UZ 2 · `X` Gegnerschuss · `H` Gegentor · `J` Tor · `B`/`N` Bully · `P` Strafe oder Penalty |
| Durchgang 1, Blöcke | `1` `2` `3` Angriff A1–A3 · `Q` `W` `E` Verteidigung V1–V3 · `4`–`8` wie oben |
| Durchgang 1, 6er-Reihe | dieselbe Reihentaste ≤ 5 s nochmal = nächster Kandidat für „draußen“ |
| Durchgang 1 (β) | nach `X`: `1` Tor · `2` gehalten · `3` geblockt (dann Blocker per Positionstaste, `0` anderer) · `4` vorbei · `Enter` unbekannt · `K` nächster Gegnerschuss ohne Ergebnis |
| Durchgang 2 | `1`–`6` Spieler nach Position · `0` anderer Spieler · `A S D F G` Start · `Q W E R T` Ende · nach `E`: `1`–`4` Schussergebnis |
| Immer | `O` Unterbrechung · `Strg+Z` rückgängig · `Esc` (oder Rücktaste) Kette verwerfen |
| Immer (β) | `M` Szene markieren · `L` nächster Schuss ohne Ort |
| Ein Bildschirm | `Z` Theatermodus an/aus |
| Playlist (β) | `N` nächste Szene · `V` vorherige · `Esc` schließen |

**Geschwindigkeit:** Hohe Tempi (2,5×, 3×, 4×) sind für Durchgang 1 gedacht; ab 4× ist das Video
stumm. Bei 3–4× landen Eingaben durch die Reaktionszeit 1–2 s Videozeit zu spät – Wechsel deshalb
lieber kurz zurückspulen und genau setzen. Im Experimentmodus gibt es neben dem Tempo das Feld
„Ausgleich β“ (Reaktionszeit in Sekunden, pro Rechner gemerkt, Standard 0): Bei laufendem Video
zieht das Tool dann Reaktionszeit × Tempo von jeder Eingabe ab.

**Frameweise:** Umschalt + Komma / Umschalt + Punkt springt ein Bild zurück bzw. vor und hält das
Video an. Die Bildrate erkennt das Tool beim Abspielen mit 1× (Anzeige z. B. „25 fps“ neben dem
Tempo, bis dahin „30 fps?“).

Spielerbelegung im GF 2-2-1: `1` LV · `2` RV · `3` LF · `4` RF · `5` TOP · `6` Torwart.
Die Taste steht klein auf jedem Spielerbutton.

## Auswertung

Alle Werte gibt es für das Gesamtspiel und für jedes Drittel einzeln.

**Übersicht**
- **Plausibilitätschecks:** Abgleich mit dem Spielbericht, Lücken ohne Reihe auf dem Feld,
  offene Ketten, Unterbrechungen ohne Ende, Tore ohne Bully, Ketten mit langen Lücken (β)
- **Spielertabelle:** Eiszeit, Einsätze, Ballgewinne, Schüsse nach Ergebnis, Bullys, Pässe,
  Fehlpässe, Ballverluste, Plus/Minus; im Experimentmodus zusätzlich Spielzeit (geschätzt), CF,
  CA, CF %, Ballbesitzanteil, Konter verursacht (β)
- **Reihenvergleich:** Eiszeit, Schüsse und Gegnerschüsse, Tore, Werte pro 10 Minuten Eiszeit; im
  Experimentmodus pro 10 Minuten geschätzter Spielzeit und weitere Kennzahlen (β)
- **Passmatrix** (Heatmap) und **Passnetzwerk** pro Reihe
- **Penaltys:** Übersicht mit Schütze, Torwart und Ergebnis (nur wenn es Penaltys gibt)
- **Lose Bälle und Rückeroberungen** (β): in Spielertabelle und Reihenvergleich, Rückeroberungen =
  Ballgewinne + lose Bälle
- **Ballsicherheit** (β): Ballbilanz = (Ballgewinne + lose Bälle) − (Fehlpässe + Ballverluste),
  dazu Ballbilanz /10 und Verluste je 10 Ballkontakte (fairer Vergleich für Spieler, die viel am
  Ball sind). Weggeschlagen und Schüsse zählen nicht als Verlust.
- **Gegnerschüsse nach Ergebnis** (β): Spielertabelle mit Blocks und zugelassenen Schüssen aufs
  Tor bzw. Fenwick gegen (auf dem Feld); Tabelle „Gegnerschüsse nach Reihe“ (aufs Tor, geblockt,
  vorbei, unbekannt, Anteil aufs Tor, Blockquote, FF / FA / FF %) und „Torhüter“ (Paraden,
  Fangquote). Plausibilitätschecks für offene Ergebnisse und Blocker.

**Erweiterte Kennzahlen** (β, nur im Experimentmodus)

| Kennzahl | Bedeutung |
|---|---|
| Spielzeit (geschätzt) | Videozeit pro Drittel auf die echte Drittellänge umgerechnet, weil bei Ball im Aus die Uhr steht. Alle Werte „pro 10 min“ beziehen sich darauf. |
| Corsi (CF, CA, CF %) | Schussversuche für und gegen, während ein Spieler oder eine Reihe auf dem Feld steht. Dazu CF % relativ zum Team. |
| Ballbesitz | Ballbesitzzeit, Anteil an der Netto-Videozeit, Phasendauer, längste Phase |
| Umschalten | Konter gegen uns nach eigenem Ballverlust, eigene Konter (ohne zweite Chancen: Kette beginnt ≤ 3 s nach eigenem Schuss), Gegenpressing-Erfolg |
| Schichtverlauf | Schüsse für und gegen nach Schichtdauer (0–45 s, 45–90 s, über 90 s) |
| Bully-Wert | Was in den 10 Sekunden nach einem Bully passiert |
| Spielstand | Werte bei Führung, Gleichstand, Rückstand |
| Duos | Corsi von Spielerpaaren zusammen und getrennt |
| Über- und Unterzahl | Überzahlquote, Unterzahl überstanden, Schüsse, Ballbesitz |
| Rollen im Passnetzwerk | Wer verteilt, wer wird angespielt, Anteil an allen Pässen |

Neben jeder Quote steht die Stichprobengröße n. Werte mit n < 5 sind grau. Die genauen
Definitionen stehen in [SPEC.md](SPEC.md), Abschnitt „Kennzahlen – Definitionen“.

## Nur gleiche Stärke auswerten

Im Experimentmodus (β) steht in der Auswertung neben der Drittel-Auswahl
„Situation: Alle | 5 gegen 5 | Überzahl | Unterzahl“ (im Kleinfeld „gleiche Stärke“).

- Der Filter wirkt auf **alles**: Eiszeit, Einsätze und Werte pro 10 Minuten zählen nur die Zeit,
  in der eine Reihe dieser Situation auf dem Feld steht; Schüsse, Tore und Bullys zählen zu ihrer
  Zeit, Ketten bei ihrem Beginn, Plus/Minus nur Tore in dieser Situation. Penaltys gehören zu
  keiner Situation.
- Maßgeblich ist die gesetzte Reihe (ÜZ/UZ). Deshalb gibt es den Hinweis „Strafe aktiv, aber keine
  ÜZ/UZ-Reihe auf dem Feld?“ mit Sprunglink, falls nach einer Strafe die ÜZ-/UZ-Reihe vergessen
  wurde. Das Tool deutet nichts selbst um.
- CF, CA und FA gelten bei „Alle“ wie bisher für 5 gegen 5; unter „Überzahl“/„Unterzahl“ in
  dieser Situation (Spaltenkopf z. B. „CF (ÜZ)“). CF % rel. zeigt dort „–“.
- Der Filtername steht in jeder Überschrift. **Excel exportieren** übernimmt den Filter:
  Dateiname mit `_gleicheStaerke`, `_Ueberzahl` oder `_Unterzahl`, Hinweis oben in jedem Blatt.
- Der Filter wird nicht gemerkt: Nach dem Neuladen steht er wieder auf „Alle“.

## Szenen abspielen und Clips exportieren

(β, nur im Experimentmodus) **Jede Zahl in der Auswertung ist anklickbar.** Ein Klick öffnet eine
Playlist der zugehörigen Szenen und spielt sie im Videofenster (bzw. im Ein-Bildschirm-Modus im
eingebetteten Video) ab, mit passendem Vor- und Nachlauf (z. B. Tore 7 s davor,
3 s danach). Dazu gibt es eine Schnellauswahl „Alle Tore“, „Alle Gegentore“, „Alle Schüsse
von …“ und „Markierte Szenen“ (mit `M` gesetzt; alle oder je Kategorie, Vor-/Nachlauf 8 s / 4 s,
pro Markierung änderbar).

Jede Playlist lässt sich exportieren:
- als **CSV-Schnittliste** (Start, Ende, Beschreibung)
- als **.bat-Datei für ffmpeg**, die die Szenen aus dem Video schneidet und zu einem Clip
  zusammenfügt. Die .bat und das Video müssen im selben Ordner liegen.

## Grafiken (β)

(β, nur im Experimentmodus) Unterreiter **Grafiken** und **Torwart** in der Auswertung. Alle
Grafiken entstehen aus den vorhandenen Daten – es gibt nichts zusätzlich zu erfassen. Sie folgen
der Drittel-Auswahl und dem Situationsfilter; ein Klick auf eine Fläche spielt die Szenen.
VfB ist immer blau und durchgezogen, der Gegner orange und gestrichelt.

- **Spielverlauf:** Schussversuche beider Teams über die Zeit, Tore mit Spielstand, Über- und
  Unterzahl im Hintergrund, darunter die Reihe auf dem Feld (Blockmodell: Verteidigung und
  Angriff). Wahlweise Videozeit oder geschätzte Spielzeit, optional Ballbesitz gleitend.
- **Schicht-Zeitleiste:** jede Schicht jedes Spielers als Balken, Pausen in der Rotation
  schraffiert. Dazu **Schichtlänge vs. Ergebnis**: lohnen sich lange Schichten?
- **Ballbesitz-Fluss:** Wie starten unsere Ketten, wie viele Pässe folgen, wie enden sie – und
  wie oft führt welcher Start zu einem Schuss.
- **Duo-Matrix:** CF %, Plus/Minus, gemeinsame Zeit oder Pässe für jedes Spielerpaar.
- **Torwart:** Karte der Schüsse aufs Tor mit Paradenart, Fangquote je Zone und Schussart,
  Gegentore.

Im Excel (Experimentmodus) stehen die Grafiken als Bilder im Blatt **Grafiken**, je Block eine
Seite A4 quer mit kurzer Legende.

## Spieler-Steckbrief (β)

(β) Ein Klick auf einen Namen in der Spielertabelle öffnet eine Seite pro Spieler: Position,
Reihe bzw. Einheit, Eiszeit und Einsätze, die wichtigsten Werte als Kacheln, eigene Schusskarte,
liebste Passpartner, Eiszeit und CF % je Drittel und eine Liste seiner Szenen zum Anklicken.
**Drucken / PDF** gibt eine A4-Seite aus; **Alle Steckbriefe drucken** (in der Übersicht) eine
Seite pro Spieler – zum Verteilen nach dem Spiel. Als PDF speichern geht über den Druckdialog
des Browsers („Als PDF speichern“).

## Saison (β)

(β) Hauptreiter **Saison**: mehrere Spiele gemeinsam auswerten.

1. **Spiele hinzufügen …** und die JSON-Sicherungen der Spiele wählen (mehrere auf einmal).
2. Die Saisonansicht zeigt „Spiele mit Daten“, eine Spieler- und eine Reihen-Saisontabelle,
   Trends von Spiel zu Spiel, Saison-Schusskarten und die Saison-Duo-Matrix.
3. **Excel exportieren (Saison)** schreibt `VfB_Ulm_Saison_<Datum>_experiment.xlsx` mit allen
   Tabellen, einem Langformat (eine Zeile je Spieler und Spiel) und den Grafiken.

Gut zu wissen:
- Das gerade erfasste Spiel bleibt unberührt.
- **Saisondaten liegen nur in diesem Browser – regelmäßig „Saison exportieren“.** Die Datei
  enthält alle Saisonspiele und die Spielerzuordnung; mit „Saison importieren“ kommt alles
  zurück (auch auf einem anderen Rechner).
- Spieler werden über die Kader-ID bzw. Nummer + Name zugeordnet. Unklare Fälle (gleiche Nummer,
  anderer Name) erscheinen unter „Spielerzuordnung prüfen“.
- Werte aus Durchgang 2 (Pässe, Ballbilanz …) zählen nur aus Spielen mit Durchgang 2; „/10“
  bezieht sich dann nur auf die Zeit in diesen Spielen.
- Reihen werden nur zusammengefasst, wenn alle Spiele dasselbe Reihenmodell und dieselben
  Einheitennamen haben; sonst je Spiel. Großfeld und Kleinfeld werden nie gemischt.
- Der Situationsfilter gilt auch hier.

## Highlights für Social Media (β)

(β) In der Schnellauswahl der Szenen steht **Highlights**: Tore, Penaltys, eigene Schüsse aus dem
Slot, gefangene Paraden aus dem Slot und Markierungen der Kategorie „Social Media“. Was nicht
erfasst ist (z. B. ohne Schussorte), steht als „nicht erfasst“ in der Auswahl.

1. Highlights öffnen und unpassende Szenen **abhaken** (Tore laufen 7 s vor und 4 s nach).
2. Format wählen: **16:9 quer** (wie das Video) oder **9:16 hoch** für Instagram-Reels und Storys.
   Im Hochformat steht das ganze Bild mittig, oben und unten füllt ein unscharfer, vergrößerter
   Hintergrund – nichts wird abgeschnitten.
3. **ffmpeg .bat** herunterladen, in den Videoordner legen und doppelklicken. Die fertige MP4
   (bei Hochformat mit `_9x16` im Namen) aufs Handy übertragen und in Instagram hochladen.

## Export und Sicherung

- **Excel:** Statistik-Blätter für Gesamtspiel und jedes Drittel im Stil der Vereinsvorlage,
  Passmatrix und alle Ereignisse; im Experimentmodus zusätzlich Kennzahlen-Blätter (Corsi,
  Ballbesitz, Umschalten, Spielstand, Duos, Über-Unterzahl) und weitere Spalten (β); mit Schussort
  zusätzlich das Blatt **„Schusskarten“** (Bilder je Reihe mit Zonentabelle, eine Reihe pro A4-Seite
  quer) und das Blatt **„Schüsse“** (eine Zeile pro Schuss mit Ort in Metern, Distanz, Zone,
  Schussart, Paradenart – zum Weiterauswerten)
- **JSON:** komplette Rohdaten. Damit kann ein Spiel auf einem anderen Rechner weiterbearbeitet
  oder später neu ausgewertet werden.

**Wichtig:** Die Daten liegen während der Arbeit nur im Browser-Speicher. Speichere nach jedem
Drittel eine JSON-Sicherung. Leerst du den Browser-Cache oder wechselst du den Rechner, ist der
Stand sonst weg.

## Regeln für saubere Daten

- **Erst `D`, dann die Reihe** zu jedem Drittelbeginn
- **Ball im Aus:** Kette mit `T` beenden, beim Freischlag neu mit `D` beginnen. Sonst enthält
  die Ballbesitzzeit Stillstand.
- **Spieler erst drücken, wenn der Ball angekommen ist.** Ein Pass, der nicht ankommt, ist ein
  Fehlpass (`Q`) des Passgebers.
- **Fliegende Wechsel** immer zum gleichen Moment erfassen, z. B. wenn der erste neue Spieler
  das Feld betritt
- **Video nicht umbenennen oder verschieben**, nachdem du mit einem Spiel begonnen hast. Das Tool
  erkennt es an Name und Größe.

## Datenschutz

- Das Video wird **nur lokal** im Browser abgespielt und nie hochgeladen.
- Alle Spieldaten bleiben im Browser des jeweiligen Rechners und in den Dateien, die du selbst
  exportierst.
- In diesem Repository liegen **keine Spieldaten, Videos oder Auswertungen**. Bitte auch keine
  hochladen (die `.gitignore` schließt sie aus).

## Bekannte Grenzen

- Die Spielzeit ist **geschätzt**: Stillstand bei Ball im Aus wird gleichmäßig über das Drittel
  verteilt angenommen. Exakt wäre es erst mit der Spieluhr aus dem Video.
- Im Standardmodus wird bei Gegnerschüssen kein Ergebnis erfasst, für den Gegner gibt es dort kein
  „aufs Tor %“ und kein Fenwick. Im Experimentmodus (β) lässt sich das Ergebnis erfassen und
  nachtragen; Quoten zählen nur Schüsse mit bekanntem Ergebnis.
- Gleichzeitige Strafen (4 gegen 4) und angezeigte Strafen werden nicht gesondert erfasst. Der
  Situationsfilter (β) richtet sich nur nach der gesetzten Reihe.
- 6er-Reihen: höchstens ein Spieler mehr als Positionen. 7er-Gruppen, Rotation in Blöcken und
  ein Wechsel des Reihenmodells pro Drittel sind für später vorgemerkt.
- Schussort (β): Klick in Kamerasicht ohne Perspektivkorrektur, an der fernen Bande daher nur
  ungefähr. Der Direktschuss (≤ 1 s nach dem Ballkontakt) ist eine grobe Näherung aus zwei
  Tastendrücken.
- Getestet mit Google Chrome unter Windows.

## Lokal nutzen und weiterentwickeln

Ohne Internet: Repository herunterladen (grüner Button „Code“ → „Download ZIP“), entpacken und
`videotagger.html` per Doppelklick in Chrome öffnen. `exceljs.min.js` muss im selben Ordner
liegen.

| Datei | Inhalt |
|---|---|
| `videotagger.html` | das komplette Tool (HTML, CSS, JavaScript in einer Datei) |
| `exceljs.min.js` | Bibliothek für den Excel-Export |
| `index.html` | Startseite für den Weblink, leitet auf das Tool weiter |
| `SPEC.md` | Spezifikation mit allen Funktionen, Tastenbelegung und Kennzahl-Definitionen |

Änderungen bitte zuerst in `SPEC.md` beschreiben und dann umsetzen. Das Tool wurde mit
Claude Code entwickelt; die SPEC ist die Grundlage für jede Erweiterung.

Ideen für später stehen am Ende der SPEC, u. a. Schussort per Klick, Zonenauswertung mit
Kamerakalibrierung und das Auslesen der Spieluhr.

## Lizenz

Code: [MIT](LICENSE). Enthält [ExcelJS](https://github.com/exceljs/exceljs) (MIT), siehe
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
