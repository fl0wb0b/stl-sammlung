# Ladeständer für iPhone 18 Pro Max und Apple Watch Series 10

Kompakter Ständer für einen MagSafe-Puck und einen Apple-Watch-Ladepuck. Das iPhone steht 18° geneigt, die Watch liegt davor auf 45°. Der Fuß ist 74 × 106 mm groß, vorn rechts ist ein vierblättriges Kleeblatt 1 mm tief eingelassen.

![Im Einsatz, nur gezeichnet](bilder/im-einsatz.png)
![Ansichten](bilder/ansichten.png)

> **Hinweis:** Entwurf, noch nicht gedruckt und nicht real getestet. Vor dem Druck die Maße an den eigenen Ladepucks und Kabeln prüfen und die Konstruktion von einer Fachkraft ansehen lassen. Nutzung auf eigenes Risiko.

- Puck- und Steckermaße stammen aus Drittquellen und Nutzermessungen, nicht von Apple.
- Kippkraft, gerechnet mit 100 g Ballast: etwa 1,4 N oben am Display. Ohne Ballast etwa 1,2 N.
- iPhone zum Abnehmen seitlich abkippen, nicht gerade nach vorn ziehen.

## Dateien

Nur **eine** der beiden Varianten drucken, passend zum MagSafe-Puck:

| Bild | Teil | MagSafe-Puck | Mulde (mm) | STL-Maße (mm) | Wände / Füllung | Filament |
|---|---|---|---|---|---|---|
| <img src="bilder/stl/staender-magsafe-15w.png" width="180" alt="staender-magsafe-15w"> | `staender-magsafe-15w` | 15 W, 55,9 × 5,3 mm | 56,2 × 5,0 | 106 × 74 × 179,5 | 4 / 20 % | ca. 127 g PETG |
| <img src="bilder/stl/staender-magsafe-25w.png" width="180" alt="staender-magsafe-25w"> | `staender-magsafe-25w` | 25 W, 55,5 × 4,4 mm | 55,8 × 4,1 | 106 × 74 × 179,5 | 4 / 20 % | ca. 127 g PETG |

Die Watch-Mulde ist in beiden 28,1 × 5,8 mm (Puck 27,8 × 6,1 mm).

`stl/` ist druckfertig ausgerichtet, `step/` für CAD, `3mf/` mit Druckeinstellungen.

## Was du brauchst

| Teil | Menge |
|---|---|
| PETG-Filament | ca. 127 g |
| Apple MagSafe-Ladegerät (15 W oder 25 W) mit USB-C | 1 |
| Apple-Watch-Ladekabel mit USB-C | 1 |
| USB-C-Netzteil mit zwei Ports: mindestens 20 W für den 15-W-Puck, 30 W für den 25-W-Puck | 1 |
| Klebegewicht Stahl 5 g, 19 mm breit, 3,8 mm hoch | 20 |
| Gummifuß rund, 10 mm, höher als 1 mm | 4 |
| Dünnes doppelseitiges Klebeband | etwas |

### Werkzeug

- Messschieber
- 3D-Drucker, Bauhöhe ab 180 mm

## Anleitung

### Vorher prüfen

1. **Pucks messen**
   Durchmesser und Dicke beider Pucks mit der Tabelle oben vergleichen.  
   Weicht etwas ab, zuerst `puck_d`, `puck_depth`, `watch_d` und `watch_depth` in `quellen/stand.part.txt` ändern.
2. **Stecker und Kabel messen**
   Öffnung für den MagSafe-Stecker: 17 × 8,5 mm.  
   Öffnung für den Watch-Stecker: 14 × 9 mm.  
   Der hintere Kabelkanal ist 3,6 mm breit, an den Klemmnasen 2,4 mm.

### Drucken und zusammenbauen

1. **Ständer drucken**
   Fuß flach aufs Bett, keine Stützen.  
   0,2 mm Schichthöhe, 4 Wände, 20 % Füllung.
2. **MagSafe-Kabel einfädeln**
   Stecker von vorn hochkant durch das Fenster unter der Mulde nach hinten führen.  
   Kabel in den hinteren Kanal drücken.
3. **Watch-Kabel einfädeln**
   Stecker hinter dem Turm durch den Fuß nach unten führen.  
   Kabel im unteren Kanal nach hinten legen.
4. **Pucks einkleben**
   Mit dünnem Klebeband in die Mulden. Sie stehen etwa 0,3 mm vor.
5. **Ballast einkleben**
   In jede der zwei Taschen im Fuß 10 Gewichte in zwei Lagen.
6. **Gummifüße einkleben**
   In die vier runden Mulden an der Unterseite.

Der Ordner `quellen/` enthält die editierbaren Partdown-Dateien aus Claude 3D Builds (`main.asm.txt` ist die Baugruppe) mit den Maßen der 25-W-Variante. Für die 15-W-Variante `puck_d = 56.2 mm` und `puck_depth = 5 mm` setzen. Für andere CAD-Programme die STEP-Dateien nehmen.
