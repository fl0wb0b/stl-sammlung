# Ablufthaube für Victron MultiPlus-II 48/5000

Zweiteilige Haube für die Oberseite. Zwei 140-mm-Lüfter saugen die warme Luft hinten aus dem Spalt zwischen Dachkante und Wand und blasen sie nach oben aus.

![Ansichten](bilder/ansichten.png)

> **Hinweis:** Entwurf, noch nicht gedruckt und nicht real getestet. Vor dem Einsatz die Maße am eigenen Gerät prüfen und die Konstruktion von einer Fachkraft ansehen lassen. Nutzung auf eigenes Risiko.
>
> Ob die Haube Temperatur oder Lautstärke senkt, ist nicht belegt. Erst eine Haube bauen und testen. Internen Lüfter und Temperaturschutz des Geräts aktiv lassen. Arbeiten an 230 V nur durch eine Elektrofachkraft.

Die Maße des Geräts stammen aus der [Victron-Zeichnung](https://www.victronenergy.com/upload/documents/MultiPlus-II-48V-5000VA-230V-service-cover-screws-repositioned.pdf) (ab Seriennummer HQ2345) und sind teils daraus abgegriffen.

## Dateien

| Bild | Teil | Anzahl | STL-Maße (mm) | Wände / Füllung | Filament |
|---|---|---|---|---|---|
| <img src="bilder/stl/haube-links.png" width="180" alt="haube-links"><br><img src="bilder/stl/haube-rechts.png" width="180" alt="haube-rechts"> | `haube-links`, `haube-rechts` | je 1 | 162,5 × 151 × 95,8 | 3 / 25 % | ca. 172 g je Hälfte |
| <img src="bilder/stl/luefterdeckel-links.png" width="180" alt="luefterdeckel-links"><br><img src="bilder/stl/luefterdeckel-rechts.png" width="180" alt="luefterdeckel-rechts"> | `luefterdeckel-links`, `luefterdeckel-rechts` | je 1 | 162,5 × 150,7 × 6 | 4 / 30 % | ca. 52 g je Stück |
| <img src="bilder/stl/fanggitter-links.png" width="180" alt="fanggitter-links"><br><img src="bilder/stl/fanggitter-rechts.png" width="180" alt="fanggitter-rechts"> | `fanggitter-links`, `fanggitter-rechts` | je 1 | 142 × 79,4 × 3 | 4 / 100 % | ca. 15 g je Stück |

`stl/` ist druckfertig ausgerichtet, `step/` für CAD, `3mf/` enthält vier Druckplatten mit Einstellungen.

## Was du brauchst (eine Haube)

| Teil | Menge |
|---|---|
| Filament mit Brandklasse UL94 V-0 (ABS FR oder PC/ABS FR) | ca. 480 g |
| Lüfter Noctua NF-A14x25 G2 PWM, 12 V | 2 |
| Gewindeeinsatz M3 × 5,7 | 8 |
| Gewindeeinsatz M3 × 4 | 4 |
| Senkschraube ISO 10642 M3 × 12 | 8 |
| O-Ring 3 × 1 mm | 8 |
| Schraube ISO 7380 M3 × 6 | 4 |
| Schraube ISO 7380 M4 × 12 | 3 |
| Mutter DIN 985 M4 | 3 |
| Neodym-Magnet 10 × 3 mm, temperaturfest | 6 |
| Silikonpad 12 mm rund, 1 mm, selbstklebend | 8 |
| Silikonstifte und 1-mm-Silikonrahmen für die Lüfter, falls nicht beiliegend | 8 Stifte, 2 Rahmen |
| EPDM-Moosgummi 10 × 5 mm, selbstklebend, schwer entflammbar | ca. 1 m |
| Moosgummi 3 × 1 mm, selbstklebend, schwer entflammbar | ca. 1,2 m |
| Epoxidkleber, warmfest | etwas |
| Kabelbinder 2,5 mm | 4 |

**Für die Steuerung, je Haube:** Kabel 8-adrig (außen ca. 5 mm), DS18B20, NPN-Transistor (z. B. BC547), Widerstände 1 × 4,7 kΩ, 1 × 1 kΩ, 3 × 10 kΩ.  
**Einmal für bis zu drei Hauben:** ESP32-Entwicklungsboard, Netzteil 12 V (z. B. Mean Well HDR-30-12), Wandler 12 V auf 5 V mit mindestens 1 A.

### Werkzeug

- Messschieber und Zollstock
- Geschlossener 3D-Drucker, Bett mindestens 180 x 180 mm
- Lötkolben mit Spitze für M3-Gewindeeinsätze
- Innensechskant 2 mm und 2,5 mm
- Maulschlüssel 7 mm
- Cutter
- Multimeter

## Anleitung

### Vorher prüfen

1. **Vorher lesen: Freiraum am Gerät**
   Victron verlangt bei parallelen Geräten mindestens 10 cm Freiraum unter, über und neben dem Gerät.  
   Mit dem eigenen Freiraum vergleichen. Die Haube behebt das nicht, die Zuluft bleibt eng.
2. **Dach und Eckkappen messen**
   Noch nichts drucken, die Dachform ist aus der Victron-Zeichnung abgegriffen.  
   Zwischen den oberen Eckkappen: Der Haubenhals ist 250,6 mm breit, im Modell sind 258 mm frei.  
   Dachknick im Modell 54 mm hinter der Front, dahinter steigt das Dach leicht zur Wand.  
   Weicht etwas mehr als 2 mm ab, erst das Modell ändern.
3. **Abluftspalt und Wandabstand messen**
   Dachkante bis Wand: im Modell etwa 32 mm.  
   Gerätefront bis Wand: im Modell 148 mm.  
   Breite des Ausschnitts in der Dachkante: im Modell 289 mm.
4. **Platz für den Mittelsteg prüfen**
   In der Mitte greift ein Steg hinter die Dachkante.  
   Mit der Taschenlampe schauen, nichts in den Spalt stecken.  
   Frei sein müssen: 7 mm Breite, 14 mm nach hinten, 11 mm nach unten ab Dachkante.
5. **Platz über dem Gerät prüfen**
   Die Haube ist 302 mm breit und steht vorn 18 mm über.  
   Sie ragt 76,7 mm über das Dach, dazu kommt Platz für Hand und Abluft.  
   Mit einem Magneten testen, ob das Dachblech hält.

### Drucken und zusammenbauen

1. **Rohteile am Gerät anhalten**
   Druck nach Datenblatt des Filaments, geschlossener Drucker, gut lüften.  
   Haube und Deckel liegen mit der Oberseite auf dem Bett.  
   Beide rohen Hälften kurz auf das Gerät halten: Hals zwischen den Kappen, Steg hinter der Dachkante.  
   Passt es nicht, hier stoppen.
2. **Gewindeeinsätze einschmelzen**
   Je Hälfte 4 lange Einsätze M3 x 5,7 von oben in die Dome.  
   Je Hälfte 2 kurze Einsätze M3 x 4 von unten in die Gitterauflagen.  
   Senkrecht und bündig, dann abkühlen lassen.
3. **Magnete einkleben**
   Je Hälfte 3 Magnete mit Epoxid in die runden Taschen der Füße.  
   Sie dürfen nicht überstehen. Die Polung ist egal, das Dach ist Stahlblech.  
   Voll aushärten lassen.
4. **Silikonpads unter die Füße kleben**
   Je Hälfte 3 Pads über die Magnete, 1 Pad unter die vordere Stütze.  
   So soll nichts hart auf dem Blech liegen.
5. **Beide Hälften verschrauben**
   Auf ebener Fläche ausrichten, die Oberkanten müssen fluchten.  
   Von oben in den offenen Kasten greifen: Schrauben M4 x 12 von rechts durch die Mittelwand, Muttern links.  
   Handfest anziehen, Kunststoff nicht quetschen.
6. **Fanggitter einsetzen**
   Von oben, die Vorderkante steil nach unten geneigt.  
   Vorderkante unter die Auflagen führen, flach schwenken, dann die Zungen in die Schlitze der Rückwand schieben.  
   Je Seite 2 Schrauben M3 x 6 von unten.  
   Es soll Kleinteile auffangen, bevor sie ins Gerät fallen. Nie weglassen.
7. **Moosgummi aufkleben**
   Flächen entfetten.  
   Band 10 x 5 mm unter den Flansch, dazu ein gerades Stück auf die Rückseite.  
   Reststück in die linke Kerbe, dort kommt kein Kabel durch.
8. **Lüfter richtig herum an die Deckel**
   Die Seite mit dem runden Aufkleber und den Streben muss nach OBEN zum Gitter zeigen, dorthin bläst der Lüfter.  
   Das Bild zeigt es richtig: Aufkleber beim Gitter, glatte Nabe unten.  
   Mit 4 Silikonstiften und 1 mm Silikon dazwischen befestigen, schmales Band auf den Deckelrand.  
   Rad von Hand drehen, es darf nicht streifen.
9. **Deckelschrauben sichern**
   Je Deckel 4 Senkschrauben M3 x 12 von oben durchstecken.  
   Von unten je einen O-Ring aufschieben, er soll die Schraube am Deckel halten.
10. **Kabel anlöten**
   Von beiden Verlängerungen NA-EC1 das Ende verwenden, in das der Lüfterstecker passt.  
   Noctua-Farben: gelb 12 V, schwarz GND, blau PWM, grün Tacho.  
   12 V, GND und PWM beider Lüfter gemeinsam, jeder Tacho auf eine eigene Ader.  
   Fühler: 3,3 V und Daten auf je eine Ader, GND gemeinsam. Eine Ader bleibt frei.  
   Das beiliegende Y-Kabel nicht nehmen, es meldet nur eine Drehzahl.
11. **Lüfterrichtung prüfen**
   Vor dem Einbau 12 V anlegen, Deckel mit dem Gitter nach oben.  
   Einen Papierstreifen über jedes Gitter halten: Er muss nach oben fliegen.  
   Sonst den Lüfter umdrehen.  
   Danach beide Drehzahlen und den Fühler am ESP32 prüfen.
12. **Kabel und Fühler in der Haube befestigen**
   Leitung zum linken Lüfter über dem Fanggitter durch das Fenster zwischen den Kammern führen.  
   Im Modell gibt es keinen Fühlerhalter: Den DS18B20 mit Kabelbinder zwischen Fanggitter und Lüfter in die Abluft setzen, ohne den Lüfter zu berühren.  
   Kabel rechts an der Öse zugentlasten, dann hinten durch die offene Kerbe zur Wand.  
   Nichts darf in ein Lüfterrad reichen.
13. **Deckel aufschrauben**
   Lüfter anstecken, Deckel gerade von oben einsetzen, kein Kabel einklemmen.  
   Je 4 Schrauben über Kreuz handfest anziehen, bis das Band anliegt.
14. **Das MultiPlus bleibt geschlossen**
   Es hängt fertig an der Wand, das Bild zeigt nur seine Teile.  
   Kein Blech öffnen, nichts in den Abluftspalt fallen lassen.  
   Dach entstauben und entfetten.
15. **Haube auf das Gerät setzen**
   Das Gehäuse des MultiPlus bleibt zu.  
   Haube fertig montiert von oben absenken, Rückseite an der Wand, Kabel in der Kerbe.  
   Der Mittelsteg greift hinter die Dachkante.  
   Alle Füße müssen aufliegen, nichts darf kippeln oder nach vorn rutschen.
16. **Steuerung anschließen**
   12 V aus dem eigenen Netzteil, der ESP32 über den 5-V-Wandler. GND überall verbinden.  
   PWM: ESP32 über 1 kΩ an die Basis, 10 kΩ von Basis nach GND, Emitter an GND, Kollektor an PWM. Das Signal ist damit invertiert.  
   Jeder Tacho mit 10 kΩ, Fühlerdaten mit 4,7 kΩ nach 3,3 V.  
   ESP32 abziehen: Beide Lüfter sollen dann voll laufen.
17. **Erste Haube testen**
   Interner Lüfter und Temperaturschutz des MultiPlus bleiben aktiv.  
   Unter Volllast Temperatur, Ladestrom und Geräusch mit und ohne Haube vergleichen.  
   Dann die Haubenlüfter abschalten: Wird das Gerät deutlich wärmer oder regelt früher ab, die Haube abnehmen.  
   In den ersten Tagen Sitz, Kabel und Verformung prüfen.  
   Erst danach weitere Hauben drucken.

## Steuerung

- `steuerung/mp2-luefter.yaml`: ESPHome für ESP32 und bis zu drei Hauben. Verdrahtung steht oben in der Datei. Zugangsdaten nach `secrets.example.yaml` in eine eigene `secrets.yaml` eintragen.
- `steuerung/mp2-luefter-flow.json`: Node-RED-Flow. Nach dem Import die Broker-Adresse eintragen.
- Regelung nach Ablufttemperatur läuft im ESP32, auch ohne WLAN. Startwerte: ab 38 °C hochregeln, ab 52 °C volle Drehzahl. Bei Fühlerfehler laufen die Lüfter voll.
- Auf echter Hardware noch nicht getestet.

Der Ordner `quellen/` enthält die editierbaren Partdown-Dateien aus Claude 3D Builds (`main.asm.txt` ist die Baugruppe). Für andere CAD-Programme die STEP-Dateien nehmen.
