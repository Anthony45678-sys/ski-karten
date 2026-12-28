# ski-karten

Geländedaten für die App „Pistentagebuch“ rund um 5.153 Skigebiete. Die App lädt beim Öffnen eines Gebiets genau die Dateien, die sie dafür braucht:

- `0117daba3e/`: Höhen, Wald und Seen, eine kleine Datei pro Gebiet
- `land-1/`: feine Bilder der Landschaft für die Karte (Hänge, Wald, Fels, Seen, Gletscher), eine Datei pro Gebiet und eine pro Stück der Berge ringsum

Hier liegen nur freie Geodaten, kein App-Code und keine persönlichen Daten. Jeder Ordner gehört zu einer Datenversion und bleibt unverändert liegen, damit ältere Apps weiter laden können.

## Herkunft und Lizenzen

- **`0117daba3e`, Seen:** © OpenStreetMap-Mitwirkende, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), über Overture Maps Foundation. Die Dateien dieses Ordners sind eine abgeleitete Datenbank und stehen ebenfalls unter der ODbL 1.0.
- **`0117daba3e`, Wald:** ESA WorldCover 2020, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), über Overture Maps Foundation
- **`land-1`, Wald, Fels, Seen, Gletscher:** © ESA WorldCover project 2021, enthält veränderte Copernicus-Sentinel-Daten (2021), verarbeitet vom ESA-WorldCover-Konsortium, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Für die Karte geglättet und zusammengefasst.
- **Höhen in beiden Ordnern:** [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) auf AWS, unter anderem mit Daten von SRTM, EU-DEM (Copernicus), 3DEP, data.gv.at und weiteren Landesämtern

## Dateiformat

**`0117daba3e/*.bin`:** `SKG1`, Anzahl der Blöcke (uint16), je Block x und y (uint16) und Länge (uint32), danach die Blöcke, zlib-komprimiert. Alles Little Endian. Ein Block hat 128 × 128 Zellen: Höhenunterschiede (int16, untere und obere Bytes getrennt), dann Wald und Seen als je zwei Bit.

**`land-1/*.land`:** `SKL1`, CRC-32 von allem danach (uint32), Karteneinheiten pro Zelle, Spalten, Zeilen, 0 (je uint16), x und y der linken oberen Ecke, Länge des ersten und des zweiten Bildes (je uint32), danach die beiden Bilder als WebP. Eine Karteneinheit ist der Erdumfang geteilt durch 2^25 (Web-Mercator). Das erste Bild ist grau und enthält untereinander die Neigung nach Osten und nach Süden, darunter nebeneinander in halber Größe die Offenheit und den Fels. Das zweite enthält in Rot den Wald, in Blau über der Mitte Wasser und darunter Gletscher.
