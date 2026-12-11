# Terra peak data

The peak, trail and description files that ship inside the Terra app, published so anyone can get a free copy.

## What is here
- `peaks/`: named peaks of British Columbia and Alberta, one file per degree square. Each record holds an id, name, height, rise above its saddle, position and, where Canadian Geographical Names agrees, a name check.
- `trails/`: named footpaths from OpenStreetMap, joined end to end and thinned to 15 m.
- `trailheads/`: the trailheads of British Columbia and Alberta (OpenStreetMap's highway=trailhead points, 466 in all, so far fewer than the real ones), one file per degree square.
- `words/`: the short description written for each peak, with the sources behind it.
- `extras/`: Wikidata ids and ranges, and the opening of the Wikipedia article for some peaks.

## Licences
- Peaks, trails and the files built from them: © OpenStreetMap contributors, under the Open Database Licence (ODbL) 1.0, https://opendatacommons.org/licenses/odbl/1-0/. This database is offered under the same licence.
- Rise above the saddle is measured on the Canadian High Resolution Digital Elevation Model (MRDEM). Contains information licensed under the Open Government Licence – Canada.
- Name checks use Canadian Geographical Names. Contains information licensed under the Open Government Licence – Canada.
- Wikipedia text in `extras/` is CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Each extract names its article, and the opening paragraph is cut to three sentences. Wikidata is CC0.

The Terra app's own code is not part of this data and is not under these licences.
