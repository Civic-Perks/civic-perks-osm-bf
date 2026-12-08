# Burkina Faso — OpenStreetMap places and cities

The named places and the cities of **Burkina Faso** (BF), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 13,745 places in 2 part(s) of this repository
- 15,584 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **9 cities**, **217 towns** and 15,358 smaller settlements, 15,584 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Banfora | city | 10.6427 | -4.7526 |
| Bobo-Dioulasso | city | 11.1766 | -4.2961 |
| Dédougou | city | 12.4629 | -3.4601 |
| Fada N'Gourma | city | 12.0608 | 0.3592 |
| Kaya | city | 13.0856 | -1.0840 |
| Koudougou | city | 12.2515 | -2.3652 |
| Ouagadougou | city | 12.3682 | -1.5271 |
| Ouahigouya | city | 13.5810 | -2.4177 |
| Tenkodogo | city | 11.7828 | -0.3651 |
| Bagassi | town | 11.7472 | -3.2951 |
| Bagré | town | 11.5000 | -0.5236 |
| Baguéra | town | 10.5272 | -5.4116 |
| Bakata | town | 11.7717 | -1.8450 |
| Bama | town | 11.3996 | -4.4294 |
| Bana | town | 11.9190 | -3.3920 |
| Bangassé | town | 13.1033 | -2.6003 |
| Barsalogho | town | 13.4139 | -1.0558 |
| Batié | town | 9.8766 | -2.9209 |
| Belga | town | 12.8833 | -0.4833 |
| Bin | town | 12.0437 | -4.1455 |
| Bindé | town | 11.7490 | -1.0981 |
| Bitou | town | 11.2558 | -0.3054 |
| Biéha | town | 11.0592 | -1.8238 |
| Bogandé | town | 12.9763 | -0.1433 |
| Bokin | town | 13.0056 | -1.7950 |
| Bologo | town | 12.0333 | -0.2667 |
| Bondigui | town | 10.9079 | -3.4976 |
| Boni | town | 11.5550 | -3.3928 |
| Bonsiega | town | 13.4784 | -0.1883 |
| Boromo | town | 11.7448 | -2.9300 |
| Bouahoun | town | 11.4872 | -3.7643 |
| Bouere | town | 11.4947 | -3.6781 |
| Bougoura | town | 11.9703 | -4.4431 |
| Boulsa | town | 12.6627 | -0.5731 |
| Boura | town | 11.0409 | -2.5023 |
| Boussoukoula | town | 9.8349 | -3.0880 |
| Boussouma | town | 12.9097 | -1.0782 |
| Boussé | town | 12.6630 | -1.8975 |
| Béguédo | town | 11.7808 | -0.7339 |
| Bérégadougou | town | 10.7667 | -4.7344 |
| Cassou | town | 11.5795 | -2.0481 |
| Cinkansé | town | 11.1182 | 0.0067 |
| Dablo | town | 13.7133 | -1.1790 |
| Dandé | town | 11.5770 | -4.5545 |
| Dano | town | 11.1436 | -3.0638 |
| Dassa | town | 12.4520 | -2.6910 |
| Datomo | town | 11.9178 | -3.2367 |
| Delga | town | 14.0920 | -2.3460 |
| Didyr | town | 12.5612 | -2.6226 |
| Dindou | town | 10.0039 | -3.4526 |
| Dissin | town | 10.9432 | -2.9190 |
| Diébougou | town | 10.9687 | -3.2477 |
| Djibo | town | 14.1023 | -1.6318 |
| Djigoué | town | 10.0524 | -3.8195 |
| Donona | town | 11.9775 | -4.5702 |
| Dori | town | 14.0328 | -0.0348 |
| Doulougou | town | 11.9860 | -1.4593 |
| Douna | town | 10.6137 | -5.1076 |
| Fara | town | 11.5286 | -2.7665 |
| Founzan | town | 11.4507 | -3.2269 |

The other 166 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
