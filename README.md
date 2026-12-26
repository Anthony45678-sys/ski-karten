# ski-karten

Geländedaten für die App „Pistentagebuch“: Höhen, Wald und Seen rund um 5.153 Skigebiete, eine kleine Datei pro Gebiet. Die App lädt beim Öffnen eines Gebiets genau dessen Datei.

Hier liegen nur freie Geodaten, kein App-Code und keine persönlichen Daten. Jeder Ordner gehört zu einer Datenversion und bleibt unverändert liegen, damit ältere Apps weiter laden können.

## Herkunft und Lizenzen

- **Seen:** © OpenStreetMap-Mitwirkende, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), über Overture Maps Foundation. Die Dateien sind eine abgeleitete Datenbank und stehen ebenfalls unter der ODbL 1.0.
- **Wald:** ESA WorldCover 2020, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), über Overture Maps Foundation
- **Höhen:** [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) auf AWS, unter anderem mit Daten von SRTM, EU-DEM (Copernicus), 3DEP, data.gv.at und weiteren Landesämtern

## Dateiformat

`SKG1`, Anzahl der Blöcke (uint16), je Block x und y (uint16) und Länge (uint32), danach die Blöcke, zlib-komprimiert. Alles Little Endian. Ein Block hat 128 × 128 Zellen: Höhenunterschiede (int16, untere und obere Bytes getrennt), dann Wald und Seen als je zwei Bit.
