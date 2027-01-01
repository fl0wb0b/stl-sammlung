# Garderoben-Infotafel

Klemmhalter für eine runde Garderobenstange, einer je Kind. Drei Wendekarten zeigen den Eltern, was sie mitbringen sollen: Windeln, Wechselklamotten, Tücher. Rot heißt „bitte mitbringen“, Weiß mit Haken heißt „ist da“. Über die fünf Halter läuft der Satz „Schaut mal, was uns fehlt“, ein Wort je Halter.

![Fünf Halter auf der Stange](bilder/ansichten.png)

> **Hinweis:** Entwurf. Gedruckt sind bisher die Passprobe und ein Halter in 24 mm, die Karten in der aktuellen Form noch nicht. Vor dem Einsatz bei Kindern die Konstruktion von einer Fachkraft ansehen lassen. Nutzung auf eigenes Risiko.

- Für Stangen mit 21, 22, 23 oder 24 mm Durchmesser, ohne Schrauben
- Die Karten liegen mit gerader Oberkante auf dem Haken und pendeln sich dadurch gerade aus
- Zettelschlitz oben für Sonderfälle

## Zuerst: Passprobe drucken

`3mf/passprobe.3mf` enthält vier kurze Klammern für 21, 22, 23 und 24 mm, zusammen ca. 22 g. Jede auf die Stange drücken. Richtig ist die, die fest sitzt und sich nicht von selbst dreht. Danach nur den Halter in dieser Größe drucken.

## Dateien

| Bild | Teil | Anzahl | STL-Maße (mm) | Wände / Füllung | Filament |
|---|---|---|---|---|---|
| <img src="bilder/stl/passprobe-22mm.png" width="180" alt="passprobe-22mm"> | `passprobe-21mm` bis `passprobe-24mm` | je 1, nur zum Testen | ca. 29 × 25 × 16 | 4 / 30 % | ca. 5,5 g je Stück |
| <img src="bilder/stl/halter-22mm.png" width="180" alt="halter-22mm"> | `halter-21mm` bis `halter-24mm` | 5 in der passenden Größe | ca. 41 × 34 × 108 | 4 / 30 % | ca. 37 g je Stück |
| <img src="bilder/stl/karte-windeln.png" width="180" alt="karte-windeln"><br><img src="bilder/stl/karte-wechselklamotten.png" width="180" alt="karte-wechselklamotten"><br><img src="bilder/stl/karte-tuecher.png" width="180" alt="karte-tuecher"> | `karte-windeln`, `karte-wechselklamotten`, `karte-tuecher` | je 5 | 34 × 42 × 3 | 3 / 100 % | ca. 4,6 g je Stück |
| <img src="bilder/stl/satz-1-schaut.png" width="180" alt="satz-1-schaut"><br><img src="bilder/stl/satz-2-mal.png" width="180" alt="satz-2-mal"><br><img src="bilder/stl/satz-3-was.png" width="180" alt="satz-3-was"><br><img src="bilder/stl/satz-4-uns.png" width="180" alt="satz-4-uns"><br><img src="bilder/stl/satz-5-fehlt.png" width="180" alt="satz-5-fehlt"> | `satz-1-schaut` bis `satz-5-fehlt` | je 1 | 105 × 22 × 1,8 | siehe 3MF | ca. 5,3 g je Stück |

Bei Passprobe und Halter ist die 22-mm-Größe abgebildet, die anderen unterscheiden sich nur im Klammerdurchmesser. Karten und Wortstreifen sind von der Druckbettseite gezeigt.

- `3mf/` ist der einfachste Weg: `passprobe`, `halter-…` (5 Stück), `karten` (alle 15), `karten-test` (je eine zum Ausprobieren, ca. 14 g) und `satzband` (alle 5) mit Farben und Druckeinstellungen.
- `stl/`: Karten und Wortstreifen bestehen aus zwei Dateien, `-weiss` und `-rot`. Beide zusammen als ein Objekt mit mehreren Teilen laden, sie liegen passend zueinander.
- `step/` ist für CAD.

## Was du brauchst

| Teil | Menge |
|---|---|
| PETG weiß und rot | zusammen ca. 280 g, dazu ca. 22 g für die Passprobe und der Spülabfall beim Farbwechsel |
| Dünner Gummistreifen, nur falls sich ein Halter dreht | nach Bedarf |

Die Karten und Wortstreifen brauchen einen Drucker mit Farbwechsel. Halter und Passprobe sind einfarbig.

### Platz an der Garderobe

| | |
|---|---|
| Halter | 108 mm breit, 40 mm hoch |
| Abstand von Halter zu Halter | mindestens 110 mm, gezeichnet mit 120 mm |
| Unterkante der Karten | 43 mm unter der Stangenmitte |

## Anleitung

### Drucken

1. **Passprobe**, siehe oben.
2. **Halter:** fünf Stück, stehend wie in der 3MF ausgerichtet, ohne Stützen. Brim einschalten.
3. **Karten und Wortstreifen:** Filament 1 weiß, Filament 2 rot. Die rote Seite liegt auf dem Druckbett.

Erst `karten-test.3mf` drucken und am ersten Halter einhängen, dann den Rest.

**Änderung vom 01.01.2027:** Die Aussparung der Karten ist jetzt rechteckig und 25,5 mm breit. Mit den früheren schrägen Ecken blieben gedruckte Karten durch Reibung schief hängen. Nur die Karten sind neu, schon gedruckte Halter passen weiter.

### Montieren

![Halter mit Karten](bilder/halter.png)

1. Wortstreifen von rechts in die Schiene schieben. Reihenfolge: Schaut, mal, was, uns, fehlt.
2. Halter von vorn auf die Stange drücken, eine Seite zuerst.
3. Karten einhängen: ca. 4 mm anheben, über die Hakennase führen, absenken. Zum Wenden genauso abnehmen.
4. Dreht sich ein Halter mit der Zeit, einen dünnen Gummistreifen zwischen Klammer und Stange legen.

## Grenzen

- Der Halt der Karten ist simuliert (eine starre Karte am Haken, verschiedene Reibwerte), nicht real getestet. Sie pendelt sich gerade aus und bleibt bei leichten Stößen hängen. Ein kräftiger Stoß schräg von unten kann sie aushängen. Seitlich hat sie bis ca. 3 mm Spiel, nach vorn und hinten ein paar Grad.
- Die Klemmkraft ist nur überschlagen, nicht gemessen. PETG gibt mit der Zeit etwas nach.
- Der Halter trägt nur die Karten. Keine Jacken oder Taschen daran hängen.
- Die Karten sind lose Teile und kein Spielzeug. Außer Reichweite kleiner Kinder anbringen und beschädigte Karten aussortieren.

Der Ordner `quellen/` enthält die editierbaren Partdown-Dateien aus Claude 3D Builds (`main.asm.txt` ist die Baugruppe, `rail_d` der Stangendurchmesser). Für andere CAD-Programme die STEP-Dateien nehmen. Schrift der Wortstreifen: Pacifico (SIL Open Font License).
