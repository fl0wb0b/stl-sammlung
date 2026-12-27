# Kabelhalter für innovaphone 19-Zoll-Einbaurahmen

Zwei flache Wannen für Patchkabel vor dem 19"-Einbaurahmen 01-00999-001 mit zwei Gateways (1 HE), ausgelegt für IP29-8 und IP29-20. Der linke Halter führt die Kabel des linken Gateways nach links, der rechte die des rechten nach rechts. Außen gehen sie nach oben oder unten weg. Beide sitzen unter den vorhandenen Rackschrauben und sind nicht miteinander verbunden. Der Rand ist nur 11 mm hoch, damit LEDs und Reset-Knopf frei bleiben.

![Ansichten](bilder/ansichten.png)

> **Hinweis:** Entwurf, noch nicht gedruckt und nicht real getestet. Vor dem Druck die Maße am eigenen Gerät prüfen und die Konstruktion von einer Fachkraft ansehen lassen. Nutzung auf eigenes Risiko.

- Außenmaße von Rahmen und Gateways stammen aus den Datenblättern. Buchsen, LEDs und Reset-Knopf sind aus Produktfotos abgelesen, auf etwa 1 mm genau.
- Die Gateways im Modell sind vereinfacht, beim IP29-20 fehlen die Port-LEDs unter den Buchsen. Eingesteckte Kabel können einzelne davon verdecken.

## Dateien

| Bild | Teil | Anzahl | STL-Maße (mm) | Wände / Füllung | Filament |
|---|---|---|---|---|---|
| <img src="bilder/stl/kabelhalter-links.png" width="180" alt="kabelhalter-links"> | `kabelhalter-links` | 1 | 179 × 70 × 43,4 | 6 / 100 % | ca. 90 g PETG |
| <img src="bilder/stl/kabelhalter-rechts.png" width="180" alt="kabelhalter-rechts"> | `kabelhalter-rechts` | 1 | 179 × 70 × 43,4 | 6 / 100 % | ca. 90 g PETG |

`stl/` ist druckfertig ausgerichtet, `step/` für CAD, `3mf/` enthält beide Halter mit Druckeinstellungen.

## Was du brauchst

| Teil | Menge |
|---|---|
| PETG-Filament | ca. 179 g |
| Rackschraube, 5 mm länger als die vorhandene, falls diese nicht reicht | 4 |
| Metallscheibe für M6, 16 mm Außendurchmesser, bei wenig Platz 12 mm | 4 |
| Klettband, bis 18 mm breit | bis zu 6 Stück |

### Werkzeug

- Messschieber
- 3D-Drucker, Druckbett ab 200 × 160 mm für beide Halter zusammen
- Schraubendreher passend zu den Rackschrauben

## Anleitung

### Vorher prüfen

1. **Platz bis zur Racktür messen**
   Der Halter ragt 70 mm vor den Rahmen.
2. **Höhe der LEDs messen**
   Sie müssen mehr als 11,5 mm über der Unterkante der HE sitzen.  
   Aus Fotos geschätzt: LEDs etwa 13 mm, Reset-Knopf etwa 17 mm.
3. **Rackschrauben prüfen**
   Sie klemmen 5 mm mehr als bisher. Kopf oder Scheibe höchstens 16 mm Durchmesser.  
   Eine 16-mm-Scheibe ragt unten etwa 2 mm in die nächste HE.
4. **Kabel messen**
   Die Wanne ist innen 34 mm breit. Das reicht für 6 Kabel nebeneinander bis etwa 5,6 mm Durchmesser.

### Drucken und einbauen

1. **Halter drucken**
   Flach aufs Bett, keine Stützen.  
   0,2 mm Schichthöhe, 6 Wände, 100 % Füllung. Die Rechenwerte unten gelten nur damit.
2. **Halter anschrauben**
   Rahmen abstützen und immer nur eine Seite lösen.  
   Halter vor das Rahmenohr setzen, Metallscheiben unterlegen, mit den Rackschrauben befestigen.  
   Mit etwa 1 Nm anziehen, höchstens 2 Nm, kein Akkuschrauber.
3. **Kabel einlegen**
   Kabel einstecken, nach vorn in die Wanne legen und zur Außenseite führen.  
   Rechts nebeneinander legen, nicht stapeln, sonst verdecken sie die LEDs.
4. **Mit Klettband sichern**
   Bis etwa 4 RJ45-Kabel: Klettband durch die Schlitze.  
   Bei mehr Kabeln: Klettband um die ganze Wanne legen.
5. **Nach einigen Tagen nachziehen**
   PETG gibt unter der Schraube etwas nach.

## Belastung

Rechenwerte aus einer Simulation, kein Praxistest:

| Belastung je Halter | Sicherheit | Verformung |
|---|---|---|
| 0,5 kg Kabel dauerhaft, 5 Jahre bei 35 °C | 5,8-fach | 2,0 mm |
| Kurzer Zug 40 N (ca. 4 kg), Kabelausgang nach unten | 9,2-fach | 0,3 mm |
| Kurzer Zug 40 N, Wannenmitte nach unten | 3,7-fach | 5,0 mm |
| Kurzer Zug 40 N, Vorderwand nach vorn | 7,7-fach | 0,8 mm |
| Kurzer Zug 40 N, Innenende zur Außenseite | 4,6-fach | 0,9 mm |

Nicht geprüft: Rucke, wiederholtes Ziehen und das Nachgeben des Kunststoffs unter den Schrauben.

Der Ordner `quellen/` enthält die editierbaren Partdown-Dateien aus Claude 3D Builds (`main.asm.txt` ist die Baugruppe). Für andere CAD-Programme die STEP-Dateien nehmen.
