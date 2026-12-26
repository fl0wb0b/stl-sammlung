# Abstandshalter für Solarmodule, 10 mm

Montagehilfe, die beim Verlegen eine 10-mm-Fuge zwischen zwei Solarmodulen vorgibt und danach wieder herausgezogen wird. Ausgelegt für Modulrahmen mit 30 mm Höhe. Der Halter ist 400 mm lang und besteht aus zwei gleichen Hälften zum Zusammenstecken. Der Anschlag liegt auf beiden Modulen auf.

![Ansichten](bilder/ansichten.png)

> **Hinweis:** Entwurf, noch nicht gedruckt und nicht real getestet. Vor dem Druck die Maße am eigenen Modul prüfen und die Konstruktion von einer Fachkraft ansehen lassen. Nutzung auf eigenes Risiko.

- Nur Montagehilfe, kein Befestigungsteil. Nicht dauerhaft in der Fuge lassen.
- Der Sitz der Zapfen ist nicht erprobt. Sie haben 0,12 mm Spiel je Seite.

## Dateien

| Teil | Anzahl | STL-Maße (mm) | Wände / Füllung | Filament |
|---|---|---|---|---|
| `abstandshalter-haelfte` | 2 | 230 × 34 × 85 | 4 / 30 % | ca. 135 g PETG |

`stl/` ist druckfertig ausgerichtet, `step/` für CAD, `3mf/` enthält eine Hälfte mit Druckeinstellungen, also zweimal drucken.

## Was du brauchst

| Teil | Menge |
|---|---|
| PETG-Filament | ca. 269 g |
| M4-Schraube mit Mutter oder Kabelbinder, falls die Steckverbindung zu locker ist | 1 |
| Schnur zum Sichern auf dem Dach | 1 |

### Werkzeug

- Messschieber
- 3D-Drucker, Druckbett ab 240 mm Breite, mit Brim ab 250 mm

## Anleitung

### Vorher prüfen

1. **Rahmenhöhe messen**
   Der Steg reicht 25 mm tief in die Fuge. Bei 30 mm Rahmenhöhe bleiben 5 mm bis zur Unterkante.
2. **Mittelklemmen prüfen**
   Sie müssen in eine 10-mm-Fuge passen. Der Halter sitzt zwischen den Klemmen, nicht an derselben Stelle.

### Drucken und zusammenstecken

1. **Hälfte zweimal drucken**
   Kopfüber auf der Griffkante, wie in der Datei ausgerichtet, ohne Stützen.  
   0,2 mm Schichthöhe, 4 Wände, 30 % Füllung, etwa 5 mm Brim.
2. **Zusammenstecken**
   Eine Hälfte um 180° drehen und die Zapfen in die Löcher drücken.  
   Sitzt es zu locker, eine M4-Schraube oder einen Kabelbinder durch das Loch in der Mitte führen.
3. **Nachmessen**
   Der Steg soll überall 10 mm dick sein, auch an der Verbindung.

### Module setzen

1. **Halter sichern**
   Mit einer Schnur am Griff gegen Herunterfallen sichern. Zuerst am Boden ausprobieren.
2. **Einstecken**
   Halter an die Kante des ersten Moduls setzen, der Anschlag liegt auf dem Rahmen.
3. **Zweites Modul andrücken**
   Der Rahmen gleitet unter den Anschlag. Dessen Unterseite steigt dafür außen um 2 mm an.
4. **Klemmen und herausziehen**
   Module festklemmen, dann den Halter an beiden Griffen gerade nach oben ziehen.

Der Ordner `quellen/` enthält die editierbaren Partdown-Dateien aus Claude 3D Builds (`main.asm.txt` ist die Baugruppe). Für andere CAD-Programme die STEP-Datei nehmen.
