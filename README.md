# ski-karten

Geländedaten für die App „Pistentagebuch“ rund um 5.153 Skigebiete. Die App lädt beim Öffnen eines Gebiets genau die Dateien, die sie dafür braucht:

- `0117daba3e/`: Höhen, Wald und Seen, eine kleine Datei pro Gebiet
- `land-1/`: feine Bilder der Landschaft für die Karte (Hänge, Wald, Fels, Seen, Gletscher), eine Datei pro Gebiet und eine pro Stück der Berge ringsum
- `scenery-1/`: Häuser, Straßen, Bahngleise, Bäche und Liftstützen rund um die Pisten, eine Datei pro Gebiet, dazu die größeren Straßen und die Bahngleise der Berge ringsum, eine Datei pro Stück

Hier liegen nur freie Geodaten, kein App-Code und keine persönlichen Daten. Jeder Ordner gehört zu einer Datenversion und bleibt unverändert liegen, damit ältere Apps weiter laden können.

## Herkunft und Lizenzen

- **`0117daba3e`, Seen:** © OpenStreetMap-Mitwirkende, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), über Overture Maps Foundation. Die Dateien dieses Ordners sind eine abgeleitete Datenbank und stehen ebenfalls unter der ODbL 1.0.
- **`0117daba3e`, Wald:** ESA WorldCover 2020, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), über Overture Maps Foundation
- **`land-1`, Wald, Fels, Seen, Gletscher:** © ESA WorldCover project 2021, enthält veränderte Copernicus-Sentinel-Daten (2021), verarbeitet vom ESA-WorldCover-Konsortium, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Für die Karte geglättet und zusammengefasst.
- **`scenery-1`:** © OpenStreetMap-Mitwirkende, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), über Overture Maps Foundation, Stand 16. Dezember 2026. Ein Teil der Häuser stammt von Microsoft, Google, Esri Community Maps und Landesämtern. Umrisse und Linien sind vereinfacht. Die Dateien dieses Ordners sind eine abgeleitete Datenbank und stehen ebenfalls unter der ODbL 1.0.
- **Höhen in `0117daba3e` und `land-1`:** [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) auf AWS, unter anderem mit Daten von SRTM, EU-DEM (Copernicus), 3DEP, data.gv.at und weiteren Landesämtern

## Dateiformat

**`0117daba3e/*.bin`:** `SKG1`, Anzahl der Blöcke (uint16), je Block x und y (uint16) und Länge (uint32), danach die Blöcke, zlib-komprimiert. Alles Little Endian. Ein Block hat 128 × 128 Zellen: Höhenunterschiede (int16, untere und obere Bytes getrennt), dann Wald und Seen als je zwei Bit.

**`land-1/*.land`:** `SKL1`, CRC-32 von allem danach (uint32), Karteneinheiten pro Zelle, Spalten, Zeilen, 0 (je uint16), x und y der linken oberen Ecke, Länge des ersten und des zweiten Bildes (je uint32), danach die beiden Bilder als WebP. Eine Karteneinheit ist der Erdumfang geteilt durch 2^25 (Web-Mercator). Das erste Bild ist grau und enthält untereinander die Neigung nach Osten und nach Süden, darunter nebeneinander in halber Größe die Offenheit und den Fels. Das zweite enthält in Rot den Wald, in Blau über der Mitte Wasser und darunter Gletscher.

**`scenery-1/*.bin`:** `SKS1`, CRC-32 von allem danach (uint32), danach zlib-komprimierte Zahlen. Jede Zahl steht in so vielen Bytes zu je sieben Bit, wie sie braucht, die niedrigsten zuerst; gerade Zahlen `2n` stehen für `n`, ungerade `2n − 1` für `−n`. Die Welt ist in Quadrate von 1.024 Karteneinheiten geteilt, und jedes steht vollständig in der Datei, auch ein leeres.

1. Anzahl der Quadrate. Je Quadrat: Zeile und Spalte als Schritt vom vorigen, dann wie viele Häuser, Linien und Stützen es hat.
2. Je Quadrat ein Byte pro Haus, danach eines pro Linie. Haus: 0 niedrig, 1 mittel, 2 hoch, dazu 64, wenn es kein Rechteck ist. Linie: 0 Hauptstraße, 1 Landstraße, 2 Ortsstraße, 3 Zufahrt, 4 Feldweg, 5 Gleis, 6 Bach, 7 Fluss, 8 Ufer eines breiten Flusses, dazu 16 im Tunnel.
3. Je Quadrat die Lage in halben Karteneinheiten ab seiner linken oberen Ecke. Häuser: die erste Ecke als Schritt vom vorigen Haus, dann bei einem Rechteck die erste Wand und die Tiefe rechts davon, sonst die Anzahl weiterer Ecken und die Schritte dorthin. Linien: der erste Punkt, die Anzahl weiterer und die Schritte dorthin. Stützen: je ein Schritt von der vorigen.
