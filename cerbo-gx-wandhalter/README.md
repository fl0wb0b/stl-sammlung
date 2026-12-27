# Wandhalter für Victron Cerbo GX

Sockel mit dem Umriss des Cerbo GX. Dahinter bleiben 30 mm für Kabel und RJ45-Stecker, oben und unten sitzen Leisten zur Zugentlastung mit Kabelbindern.

![Ansichten](bilder/ansichten.png)

> **Hinweis:** Entwurf, noch nicht gedruckt und nicht real getestet. Vor dem Einsatz die Maße am eigenen Gerät prüfen und die Konstruktion von einer Fachkraft ansehen lassen. Nutzung auf eigenes Risiko.

Gehäusemaße (154 × 78 mm) und Lochabstand (143 × 58 mm) stammen aus der [Victron-Zeichnung](https://www.victronenergy.com/upload/documents/Cerbo-GX.PDF). Die Form der Schraublaschen ist geschätzt. Laut einer Schätzrechnung hält der Halter einen kurzen Kabelzug von etwa 10 kg, unten am Rand nur knapp. Dauerlast und Dübel sind nicht geprüft.

## Dateien

| Bild | Teil | Anzahl | STL-Maße (mm) | Wände / Füllung | Filament |
|---|---|---|---|---|---|
| <img src="bilder/stl/cerbo-halter.png" width="180" alt="cerbo-halter"> | `cerbo-halter` | 1 | 153,3 × 104 × 34 | 6 / 100 % | ca. 161 g PETG |

`stl/` ist druckfertig ausgerichtet, `step/` für CAD, `3mf/` mit Druckeinstellungen.

## Was du brauchst

| Teil | Menge |
|---|---|
| PETG-Filament (oder ASA) | ca. 161 g |
| Einpressmutter M3 × 5,7 | 4 |
| Schraube ISO 7380 M3 × 10 | 4 |
| M6-Schraube mit Scheibe 12 mm, Länge und Dübel passend zur Wand | 4 |
| Kabelbinder bis 4,8 mm breit, 200 mm lang | bis zu 12 |

### Werkzeug

- Messschieber
- Zollstock oder Maßband
- Wasserwaage
- Bleistift
- 3D-Drucker, Druckbett ab 180 × 180 mm
- Lötkolben, am besten mit Einsatz für M3-Einpressmuttern
- Leitungssucher
- Bohrmaschine
- Steckschlüssel SW 10 mit Verlängerung
- Innensechskantschlüssel 2 mm
- Seitenschneider
- Zweipoliger Spannungsprüfer

## Anleitung

### Vorher prüfen

1. **Ohren am echten Cerbo messen**
   Bitte vor dem Drucken prüfen.  
   Lochabstand der Ohren: 143 × 58 mm, von Mitte zu Mitte.  
   Gehäuse: 154 × 78 mm samt Ohren.  
   Ohren etwa 3,5 mm dick. Ab 4,5 mm nimm M3 × 12 statt M3 × 10.  
   Weicht der Lochabstand ab, nicht drucken, sondern erst die Maße ändern.
2. **Platz zu den Kabelkanälen messen**
   Vom Cerbo-Gehäuse bis zum Kanal:  
   oben etwa 40 mm, unten etwa 35 mm.  
   Das ist geschätzt, mit Stecker und Kabelbogen. Steife Kabel brauchen mehr.
3. **Länge der unteren Stecker messen**
   Miss, wie weit die Stecker von Relais und Versorgung unten herausragen.  
   Die Leiste ist 17 mm lang und soll bündig enden.  
   Wenn nötig, stell am Halter „Überstand unten“ um.

### Drucken und zusammenbauen

1. **Halter drucken**
   Die Cerbo-Seite liegt auf dem Druckbett, ohne Stützen.  
   6 Wände, 100 % Füllung, 0,2 mm Schichthöhe.  
   Prüf die Werte im Slicer. Die Zugtests gelten nur damit.  
   Das Filament vorher trocknen.
2. **Halter mit der Cerbo-Seite nach oben legen**
   Die vier 4,2-mm-Bohrungen in den Ohren zeigen nach oben.  
   Reste vom Druckbett an den Kanten entfernen.
3. **Vier Einpressmuttern einschmelzen**
   Lötkolben auf etwa 230 °C stellen.  
   Mutter gerade ansetzen und langsam eindrücken, bis sie bündig ist.  
   Abkühlen lassen, dann eine M3-Schraube von Hand probieren.  
   Lötkolben und Mutter sind heiß.
4. **Cerbo und Relaiskreise freischalten**
   Ohne Cerbo fehlen ESS-Regelung und BMS-Daten, wenn sie über ihn laufen. Anlage vorher geordnet herunterfahren.  
   Versorgung des Cerbo an der Sicherung trennen, gegen Einschalten sichern, Spannungsfreiheit prüfen.  
   Relaiskontakte können Fremdspannung führen, also auch diese Kreise freischalten.  
   Erst dann die Stecker beschriften und abziehen.  
   Hängt der Cerbo schon an der Stelle, jetzt abnehmen.
5. **Vier Löcher an der Wand anzeichnen**
   Zuerst mit dem Leitungssucher prüfen.  
   Lochbild: 110 mm breit, 54 mm hoch.  
   Halter als Schablone anhalten, mit der Wasserwaage ausrichten und durch die Langlöcher anzeichnen.  
   Die Leiste mit den beiden einzelnen Schlitzen außen gehört nach unten.
6. **Löcher bohren**
   Viermal für M6. Dübel und Länge nach Wand.
7. **Halter an die Wand schrauben**
   Vier M6-Schrauben, je eine Scheibe mit 12 mm Außendurchmesser.  
   Mit SW 10 und Verlängerung durch die großen Bohrungen.  
   Alle ansetzen, ausrichten, dann handfest anziehen. Kunststoff nicht quetschen.
8. **Kabelbinder jetzt einfädeln**
   Solange der Cerbo ab ist, kommst du gut an die Schlitze.  
   Von hinten durch einen Schlitz, vorn durch die Rille, durch den nächsten zurück.  
   Dicke Kabel: einen Schlitz überspringen.  
   Außen unten: durch den Schlitz und um das Ende der Leiste.  
   Noch nicht zuziehen.
9. **Kabel hinter dem Halter verlegen**
   Kabel zwischen Wand und Halter durchführen, Enden oben und unten herausschauen lassen.  
   Nicht über Schraubenköpfe oder scharfe Kanten ziehen.  
   Das Kabel der Versorgung unten etwas zur Mitte führen, weil außen eine Rippe sitzt.
10. **Cerbo auf den Halter setzen**
   Gehäuse gerade ansetzen, die vier Ohren liegen auf den Einpressmuttern.  
   Prüfen, dass kein Kabel eingeklemmt ist.
11. **Cerbo mit vier M3 festschrauben**
   Alle vier M3 × 10 von Hand ansetzen, dann mit dem 2-mm-Schlüssel leicht anziehen.  
   Zu fest dreht die Mutter aus dem Kunststoff.
12. **Kabel um die Leisten legen, festbinden**
   Kabel vom Stecker um die Kante der Leiste nach hinten führen, einen lockeren Bogen lassen.  
   Kabelbinder zuziehen, ohne das Kabel zu quetschen, und Enden abschneiden.  
   Unten bleibt der Stecker dafür abgezogen, sonst kommst du kaum an die Schlitze.
13. **Stecker einstecken und prüfen**
   Alle Stecker nach Beschriftung einstecken, Polung der Versorgung prüfen.  
   Leicht an jedem Kabel ziehen: Am Stecker darf sich nichts bewegen.  
   Erst dann einschalten.  
   BMS, Wechselrichter, Netzwerk und Relais am Cerbo prüfen.
14. **Später: vor dem Abziehen freischalten**
   Willst du unten an einen Kabelbinder, zuerst die Versorgung des Cerbo und die Relaiskreise freischalten.  
   Dann den Stecker abziehen und den Kabelbinder tauschen.

Der Ordner `quellen/` enthält die editierbaren Partdown-Dateien aus Claude 3D Builds (`main.asm.txt` ist die Baugruppe). Für andere CAD-Programme die STEP-Dateien nehmen.
