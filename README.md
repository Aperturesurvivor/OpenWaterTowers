# OpenWaterTowers

OpenWaterTowers is an open record of water towers, standpipes and other public
water-storage tanks. It covers part of Kootenai County in North Idaho so far:
one site in Coeur d'Alene and six in Post Falls.

Each record says what the structure is, who owns it, what public documents say
about its size and age, and what is still unknown. The data is plain GeoJSON
and JSON, and a small web page in this repository shows it on a map.

<img src="assets/post-falls-spokane-street-water-tower-2026-07-16-1.jpg" alt="The Spokane Street Water Tower, an old steel tank on four lattice legs, against a cloudy sky" width="380">

*Spokane Street Water Tower in downtown Post Falls, built in 1908 and no longer
used to store water.*

## Recorded sites

There are seven records in [`data/towers.geojson`](data/towers.geojson). Each
name below links to a photo of the site.

| Site | City | Type | Capacity (gallons) | Built | In use? |
| --- | --- | --- | --- | --- | --- |
| [Industrial Standpipe](assets/cda-industrial-standpipe-2026-06-14.jpg) | Coeur d'Alene | Steel standpipe | 2 million | 1999 or 2000 (sources disagree) | Yes, in 2018 city council records |
| [Hope Avenue Water Tower](assets/post-falls-hope-ave-water-tower-2026-06-30-1.jpg) | Post Falls | Elevated steel tower | 1 million (inferred) | Unknown | Not confirmed |
| [North Postfalls Standpipe](assets/post-falls-north-postfalls-standpipe-2026-06-30-1.jpg) | Post Falls | Steel standpipe | 3.5 million (likely) | 2003 (likely) | Not confirmed |
| [Beck Road Standpipe](assets/post-falls-beck-road-standpipe-2026-07-16-1.jpg) | Post Falls | Steel standpipe | Unknown | Unknown | Not confirmed |
| [Spokane Street Water Tower](assets/post-falls-spokane-street-water-tower-2026-07-16-1.jpg) | Post Falls | Elevated steel tower | Unknown | 1908 | **No, retired.** A campaign to preserve it started in July 2026 |
| [Ford Rock Tank](assets/post-falls-ford-rock-tank-2026-07-16-1.jpg) | Post Falls | Ground-level steel tank | 260,000 | 1979 | **No, inactive** in the City's 2018 water plan |
| [Reilly Reservoirs](assets/post-falls-reilly-reservoirs-2026-07-16-4.jpg) | Post Falls | Two ground-level concrete tanks | 2 million (1 million each) | First tank 1983 or 1986 (the City's 2018 plan gives both), second 1994 | Yes, in the City's 2018 water plan |

The City of Coeur d'Alene owns the Industrial Standpipe. Ross Point Water
District owns the Hope Avenue tower. The City of Post Falls owns the other five.

All seven are marked `verified` in the data. That means the site was seen and
photographed in person in June or July 2026, and its owner was matched to
public records. It does not mean every detail is settled:

- "Inferred" and "likely" mean a public source describes a tank like this one,
  but does not clearly name this site.
- "Not confirmed" means no source in the record says whether the tank is in use.
- For the Industrial Standpipe, Ford Rock and Reilly, the answer comes from 2018
  city records and needs a newer source.

Each of the seven records also lists its open questions in the data file. The
Industrial Standpipe has a separate [research log](docs/INDUSTRIAL_STANDPIPE_RESEARCH.md).

## Candidates (not verified)

[`data/candidates.geojson`](data/candidates.geojson) lists nine more places in
and around Coeur d'Alene, Dalton Gardens, Hayden and Rathdrum that may have a
water tower. Treat them as leads. None has a field photo, a confirmed owner or
a matching public document yet.

- Five come from [OpenStreetMap](https://www.openstreetmap.org/copyright).
- Four were added by this project, mostly from looking at maps. One of these, in
  North Hayden, has been seen in Google Street View but not in person.
- Another of those four, in northwest Coeur d'Alene, has no apparent public view.
  Please don't visit it. It can only be checked from satellite images and public
  records.

## See the map

There is no hosted version of the map right now. To run it on your computer,
you need Python 3 and an internet connection. From this folder:

```sh
python3 -m http.server 4173
```

Then open <http://localhost:4173>. Recorded sites and candidates have different
markers, and clicking one shows its details and sources.

## What's in the data

| File | Contents |
| --- | --- |
| [`data/towers.geojson`](data/towers.geojson) | The seven recorded sites |
| [`data/candidates.geojson`](data/candidates.geojson) | The nine unverified candidates |
| [`data/photos.json`](data/photos.json) | Details for the 20 site photos in `assets/` |
| [`data/sources.json`](data/sources.json) | The documents, map records and field visits behind the records |
| [`data/claims.json`](data/claims.json) | Single facts, each tied to its sources |
| [`data/operators.json`](data/operators.json) | The three water utilities that own the sites |
| [`data/projects.json`](data/projects.json) | Construction, repainting and planning projects, all for the Industrial Standpipe so far |
| [`data/service-areas.geojson`](data/service-areas.geojson) | One Coeur d'Alene pressure zone, described but not drawn on the map |

[`docs/DATA_MODEL.md`](docs/DATA_MODEL.md) explains the fields.

## Contributing

Corrections, public documents, local history and photos of candidates are all
useful. The records start in North Idaho, but the long-term goal is a project
that is useful anywhere. Start with [`CONTRIBUTING.md`](CONTRIBUTING.md), and use the
[field visit checklist](docs/FIELD_CHECKLIST.md) before you go to a site.

The main rules:

- Take photos only from public places. Don't trespass or cross fences.
- Don't publish access instructions, or details of gates, locks, alarms or
  other security.
- Crop or blur security and telecom signs and equipment.
- Cite a public source, and write `unknown` rather than guess.

## License

The code is under the [MIT License](LICENSE). The data and original
documentation are under CC BY 4.0, except where a source has its own terms. The
five candidates from OpenStreetMap are under its Open Database License (ODbL).
See [`DATA_LICENSE.md`](DATA_LICENSE.md).
