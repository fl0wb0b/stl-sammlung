# Wand-Ladestation für ESSAGER YMX-320W

Ladestation zum Anschrauben an die Wand. Das Ladegerät (4× USB-C, 4× USB-A) steht verdeckt hinter einer Blende, Geräte liegen auf einer Ablage darüber und einer darunter. Die Kabel bleiben eingesteckt.

![Ansichten](bilder/ansichten.png)

> **Hinweis:** Entwurf, noch nicht gedruckt und nicht real getestet. Die Erwärmung im Laderfach ist nicht gerechnet. Vor dem Einsatz die Konstruktion von einer Fachkraft ansehen lassen. Nutzung auf eigenes Risiko. Kein offizielles Zubehör von ESSAGER.

- Außenmaß: 200 × 104 × 192 mm (B × T × H)
- Ablage oben: 200 × 100 mm, 6 Kabelausgänge je 16 × 13 mm
- Ablage unten: 200 × 88 mm, 40 mm hoch, 4 Kabelausgänge je 25 × 15 mm
- Laderfach für 108 × 75 mm, 32 bis 34 mm dick. Eigenes Gerät vorher nachmessen.

## Dateien

| Bild | Teil | Anzahl | STL-Maße (mm) | Wände / Füllung | Filament |
|---|---|---|---|---|---|
| <img src="bilder/stl/gehaeuse.png" width="180" alt="gehaeuse"> | `gehaeuse` | 1 | 192 × 104 × 200 | 6 / 50 % | ca. 699 g ASA |
| <img src="bilder/stl/blende.png" width="180" alt="blende"> | `blende` | 1 | 197 × 119 × 17 | 4 / 50 % | ca. 62 g ASA |

`stl/` ist druckfertig ausgerichtet, `step/` für CAD, `3mf/` enthält beide Teile mit Druckeinstellungen.

## Was du brauchst

| Teil | Menge |
|---|---|
| ASA-Filament | ca. 761 g |
| Senkkopfschraube 4,5 mm, Kopf höchstens 10 mm | 7 |
| Dübel passend zur Wand | 7 |
| USB-Kabel, am besten 0,3 bis 0,5 m | nach Bedarf |

### Werkzeug

- 3D-Drucker mit mindestens 200 × 200 mm Grundfläche, 200 mm Druckhöhe und für ASA geeignet
- Bohrmaschine, Wasserwaage, Schraubendreher

## Anleitung

### Drucken

1. **Gehäuse drucken**
   Auf der linken Seite stehend, wie in der 3MF ausgerichtet, ohne Stützen.  
   0,2 mm Schichthöhe, 6 Wände, 50 % Füllung. Die Rechenwerte unten gelten nur damit und nur für ASA.
2. **Blende drucken**
   Flach mit der Außenseite nach unten, ohne Stützen, 4 Wände, 50 % Füllung.

### Montieren

1. **Gehäuse anschrauben**
   Bohrbild ab der linken unteren Ecke, von vorn gesehen (waagerecht | senkrecht in mm):  
   unten 18 | 28, 100 | 28, 182 | 28, oben 18 | 162, 73 | 162, 127 | 162, 182 | 162.
2. **Kabel durchführen**
   Alle Kabel vor dem Lader durch die Ausgänge stecken, darüber sind später nur 12 mm Platz.
3. **Lader einsetzen**
   Den Standfuß abnehmen. Lader hochkant von vorn einsetzen, USB-Buchsen nach rechts, Netzkabel nach links. Etwa 5 mm anheben, über den Steg schieben, absetzen und einstecken.
4. **Blende einschieben**
   Von rechts in die Nut schieben, bis sie links anstößt und rechts über der Rastnase nach unten fällt. Rechts 200 mm, links etwas Platz für den Netzstecker lassen.  
   Zum Lösen rechts gut 1 mm anheben und herausziehen.

![Einbau in drei Schritten](bilder/einbau.png)

Nur mit eingeschobener Blende ist der Lader gegen Kippen gesichert, wenn an einem Kabel gezogen wird.

## Betrieb

- Schlitze und offene Seiten frei halten.
- Der Hersteller nennt 0 bis 40 °C Umgebung und verlangt ausreichende Belüftung. Beim ersten Laden mit hoher Last die Temperatur im Fach messen und über 40 °C nicht weiter betreiben.
- ASA ist nicht flammhemmend.
- Ein 13-Zoll-Tablet passt oben nur quer und an die Wand gelehnt. Seitlich ist es nicht gesichert.

## Belastung

Rechenwerte aus einer Simulation, kein Praxistest:

| Lastfall | Sicherheit | Verformung |
|---|---|---|
| 3 kg oben, 1,5 kg unten und Lader, 10 Jahre bei 45 °C | 2,4-fach | 0,8 mm |
| 100 N kurz auf eine Ecke der oberen Ablage | 2,4-fach | 2,4 mm |
| 100 N kurz auf eine Ecke der unteren Ablage | 2,8-fach | 4,2 mm |
| 25 N Zug am obersten USB-Stecker, nur die Leiste der Blende | 6,5-fach | 0,5 mm |

Das gilt für einen guten Druck. Bei schlechter Schichthaftung kann eine Ablage schon unter etwa 8 kg Last auf der Ecke brechen. Bei 100 N auf einer vorderen Ecke zieht rechnerisch eine Schraube mit etwa 215 N aus der Wand. Nicht geprüft: Dübel, Passung der Blende, Rastnase und Erwärmung.

Der Ordner `quellen/` enthält die editierbaren Partdown-Dateien aus Claude 3D Builds (`main.asm.txt` ist die Baugruppe). Für andere CAD-Programme die STEP-Dateien nehmen.
