# Glasfaser-Kabelführung 19 Zoll, 1 HE

Offene Kabelführung für SFP-Switches mit 12, 24 oder 48 Ports plus Erweiterungsmodul. Die Kabel gehen zwischen gerundeten Fingern nach unten und laufen in einer Rinne nach links oder rechts weg. Eine Stahlblindplatte trägt die Last.

![Im Einsatz, nur gezeichnet](bilder/im-einsatz.png)
![Ansichten](bilder/ansichten.png)

> **Hinweis:** Entwurf, noch nicht gedruckt und nicht real getestet. Vor dem Einsatz die Maße am eigenen Gerät prüfen und die Konstruktion von einer Fachkraft ansehen lassen. Nutzung auf eigenes Risiko.

- Tiefe vor der Rackebene: 50 mm. Mit Steckern und Kabelbogen etwa 58 mm Platz bis zur Tür einplanen.
- Einlegeschlitz: 3,2 mm. Zuerst nur eine Hälfte drucken und mit den eigenen Kabeln testen.
- Bei 48 Ports plus Modul, alle Kabel zu einer Seite, wird die Rinne eng (überschlagen etwa drei Viertel voll).

## Dateien

| Bild | Teil | Anzahl | STL-Maße (mm) | Wände / Füllung | Filament |
|---|---|---|---|---|---|
| <img src="bilder/stl/linke-haelfte.png" width="180" alt="linke-haelfte"> | `linke-haelfte` | 1 | 218,4 × 48 × 39 | 5 / 30 % | ca. 146 g |
| <img src="bilder/stl/rechte-haelfte.png" width="180" alt="rechte-haelfte"> | `rechte-haelfte` | 1 | 227 × 48 × 39 | 5 / 30 % | ca. 153 g |

`stl/` ist druckfertig ausgerichtet, `step/` für CAD, `3mf/` mit Druckeinstellungen.

## Was du brauchst

| Teil | Menge |
|---|---|
| PC/ABS-Filament mit UL94 V-0, z. B. Spectrum PC/ABS FR V0 | ca. 300 g |
| 19-Zoll-Blindplatte 1 HE, Stahl 2 mm, flach, ohne umgekantete Ränder | 1 |
| Senkschraube ISO 10642 M4 × 16 | 8 |
| Sicherungsmutter DIN 985 M4 | 8 |
| Rackschraube M6 mit Käfigmutter | 4 |

### Werkzeug

- Akkuschrauber oder Bohrmaschine
- Metallbohrer 4,5 mm
- Körner und Hammer
- Inbusschlüssel 2,5 mm
- Schraubenschlüssel 7 mm
- Feile oder Entgrater
- Stift

## Anleitung

### Vorher prüfen

1. **Platz im Schrank messen**
   Von der Rackebene bis zur geschlossenen Tür.  
   Gebraucht werden etwa 58 mm: Stecker etwa 45 mm, dazu der Kabelbogen.  
   Stehen die Stecker weiter vor, Winkel-Knickschutz verwenden.

### Drucken und zusammenbauen

1. **Hälften zusammenstecken**
   Linke Hälfte flach hinlegen.  
   Rechte Hälfte von oben auf den Schwalbenschwanz drücken, bis beide Böden eben sind.  
   Klemmt es, die zwei schmalen Rippen am Zapfen etwas abschaben.
2. **Löcher in der Stahlplatte anzeichnen**
   Führung mittig auf die Platte legen, links und rechts gleich viel Rand.  
   Unterkante der Führung knapp über der Plattenkante.  
   Durch die acht Löcher anzeichnen, dann die Führung wieder abnehmen.
3. **Acht Löcher bohren**
   Führung vorher abnehmen, Platte festspannen.  
   Körnen, mit 4,5 mm bohren, Löcher entgraten.  
   Späne nicht im Netzwerkschrank machen.
4. **Führung anschrauben**
   Senkschrauben von vorn durch die Lücken stecken.  
   Von hinten die Muttern aufdrehen.  
   Erst alle ansetzen, dann von der Mitte nach außen handfest anziehen.
5. **Unter den Switch ins Rack setzen**
   Direkt in die Höheneinheit unter dem Switch.  
   Mit vier M6-Schrauben an den Rackschienen befestigen.
6. **Kabel einlegen**
   Jedes Kabel einzeln durch den schmalen Schlitz von oben in die Lücke unter seinem Port drücken.  
   Hinten in der Rinne nach links oder rechts führen.  
   Nicht straff ziehen: beim Einlegen mindestens 20 mm Radius, fertig verlegt mindestens 10 mm.

Der Ordner `quellen/` enthält die editierbaren Partdown-Dateien aus Claude 3D Builds (`main.asm.txt` ist die Baugruppe). Für andere CAD-Programme die STEP-Dateien nehmen.
