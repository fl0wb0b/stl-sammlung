# Matchbox-Wandhalterung

Wandmodul zum Schrauben für lose Spielzeugautos im Maßstab um 1:64, zum Beispiel Matchbox und Hot Wheels. Ein Modul fasst 15 Autos in 5 Reihen. Weitere Module lassen sich nach rechts und nach oben anbauen.

![Vier Module mit Autos](bilder/ansichten.png)

> **Hinweis:** Entwurf, noch nicht gedruckt und nicht real getestet. Vor dem Einsatz die Konstruktion von einer Fachkraft ansehen lassen. Nutzung auf eigenes Risiko. Kein offizielles Zubehör von Mattel.

- Rastermaß je Modul: 249 × 230 mm, Tiefe 50 mm
- Platz je Auto: ca. 78 mm lang, 35 mm breit, 32 mm hoch. Längere oder höhere Modelle passen nicht.

## Dateien

| Bild | Teil | Anzahl | STL-Maße (mm) | Wände / Füllung | Filament |
|---|---|---|---|---|---|
| <img src="bilder/stl/wandmodul.png" width="180" alt="wandmodul"> | `wandmodul` | 1 je 15 Autos | 236 × 50 × 255 | 5 / 35 % | ca. 766 g PETG |
| <img src="bilder/stl/passprobe.png" width="180" alt="passprobe"> | `passprobe` | 2, nur zum Testen | 30 × 7,4 × 36 | 3 / 20 % | ca. 6 g PETG je Stück |

`stl/` ist druckfertig ausgerichtet, `step/` für CAD, `3mf/` enthält das Modul mit Druckeinstellungen.

## Was du brauchst

| Teil | Menge je Modul |
|---|---|
| PETG-Filament | ca. 766 g |
| Senkkopfschraube 4 × 40 mm, Kopf höchstens 9 mm | 4 |
| Dübel passend zur Wand, bei Gipskarton Hohlraumdübel | 4 |

### Werkzeug

- 3D-Drucker mit mindestens 240 × 60 mm Grundfläche und 256 mm Druckhöhe
- Bohrmaschine, Wasserwaage, Schraubendreher

## Anleitung

### Drucken

1. **Passprobe drucken**
   Zweimal drucken. Die Zunge der einen muss von vorn ohne Kraft unter die Tasche der anderen passen.  
   Sitzt sie zu stramm oder zu locker, in `quellen/modul.part.txt` den Wert `gap` ändern.
2. **Modul drucken**
   Auf der linken Seite stehend, wie in der 3MF ausgerichtet, ohne Stützen. Brim einschalten.  
   Nicht flach auf den Rücken legen, sonst brechen die Böden an den Schichten deutlich früher ab.  
   0,2 mm Schichthöhe, 5 Wände, 35 % Füllung. Die Rechenwerte unten gelten nur damit und nur für PETG.

### Montieren

![Zwei Module, auseinandergezogen](bilder/andocken-oben.png)

1. **Erstes Modul unten links anschrauben**
   Bohrbild 106 mm waagerecht × 184 mm senkrecht, seitlich mittig, untere Löcher 37 mm über der Unterkante.  
   Die Rückwand muss flach anliegen, die Unterkante also über die Fußleiste setzen.
2. **Nächstes Modul ansetzen**
   Bohrbild um 249 mm nach rechts oder 230 mm nach oben versetzen.  
   Modul von vorn über die Zunge des vorhandenen setzen und mit 4 eigenen Schrauben befestigen.  
   Die Zunge richtet nur aus, sie trägt nicht.

## Belastung

Rechenwerte aus einer Simulation, kein Praxistest. Belastung jeweils kurz an der Vorderkante, 100 N nach unten und 50 N nach vorn, zusammen etwa 11 kg:

| Boden | Sicherheit | Verformung |
|---|---|---|
| Mittlere Reihe | 2,4-fach | 0,9 mm |
| Unterste Reihe | 2,1-fach | 0,7 mm |

Das gilt für einen guten Druck. Bei schlechter Schichthaftung kann ein Boden schon bei etwa 8 kg brechen. Die Böden sind nicht zum Draufstehen oder Klettern gedacht. Nicht geprüft: Dübel, Stöße, dauerhaftes Ziehen und PLA.

Kleine Autos und Teile gehören nicht in Reichweite von Kindern unter 3 Jahren.

Der Ordner `quellen/` enthält die editierbaren Partdown-Dateien aus Claude 3D Builds (`main.asm.txt` ist die Baugruppe). Für andere CAD-Programme die STEP-Dateien nehmen.
