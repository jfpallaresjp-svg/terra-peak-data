# Terra peak data

The peak, trail and description files that ship inside the Terra app, published so anyone can get a free copy.

## What is here
- `peaks/`: named peaks of British Columbia and Alberta, one file per degree square. Each record holds an id, name, height, rise above its saddle, position and, where Canadian Geographical Names agrees, a name check.
- `trails/`: named footpaths from OpenStreetMap, joined end to end and thinned to 15 m.
- `trailheads/`: trailheads of British Columbia and Alberta, one file per degree square, from three sources told apart by `k`: OpenStreetMap's highway=trailhead points (no `k`, 466), Parks Canada's Trailhead areas (`k` "pc", 118) and trail starts inferred where a named trail meets a road a car can use or lies within 150 m of a car park (`k` "i", 5,704, with `w` saying which: "r", "p" or "rp"). The inferred ones are a guess and fainter on the map.
- `words/`: the short description written for each peak, with the sources behind it.
- `extras/`: Wikidata ids and ranges, and the opening of the Wikipedia article for some peaks.

## Licences
- Peaks, trails and the files built from them: © OpenStreetMap contributors, under the Open Database Licence (ODbL) 1.0, https://opendatacommons.org/licenses/odbl/1-0/. This database is offered under the same licence.
- Trailheads: the tagged and inferred ones © OpenStreetMap contributors (ODbL). Parks Canada's contain information licensed under the Open Government Licence – Canada (Facilities and Installations point layer).
- Rise above the saddle is measured on the Canadian High Resolution Digital Elevation Model (MRDEM). Contains information licensed under the Open Government Licence – Canada.
- Name checks use Canadian Geographical Names. Contains information licensed under the Open Government Licence – Canada.
- Wikipedia text in `extras/` is CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Each extract names its article, and the opening paragraph is cut to three sentences. Wikidata is CC0.

The Terra app's own code is not part of this data and is not under these licences.
