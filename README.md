# Morocco ONCF GTFS: Proof of Concept

**An unofficial GTFS feed for the Moroccan railway network (ONCF) and its
Supratours coach connections.** As of today, no official GTFS feed exists for
Morocco's national rail operator. This project is a proof of concept showing
that a usable, standards-compliant feed is achievable and an invitation to
make an official one happen.

📦 **[Download: oncf-gtfs.zip](oncf-gtfs.zip)**

## What's inside

| | |
|---|---|
| Agencies | ONCF (RICS `0093`) · Supratours (`SUPRATOURS`) |
| Routes | 48 (bidirectional, `direction_id` set) |
| Trips | 354 / day pattern |
| Stops | 217 (73 stations, 119 platforms, 25 entrances) |
| Stop times | 2,912 |
| Shapes | 72 (all rail trips) |
| Fares | TNR network, Fares v2 (59 products, 584 OD rules) |
| Validity | ~2 years from generation date |

All four ONCF/Supratours products are covered, with extended GTFS route types:

| Product | route_type | Description |
|---|---|---|
| **Al Boraq** | 101 | High-speed rail (LGV Tanger–Kenitra) |
| **Al Atlas** | 102 | Long-distance intercity trains |
| **TNR** | 109 | Suburban shuttles, modeled as their [four real lines](https://fr.wikipedia.org/wiki/Train_navette_rapide) |
| **Supratours** | 202 | National coach network connecting rail to non-rail cities |

TNR trips are grouped onto the network's four actual lines rather than raw
origin–destination pairs: **Casablanca–Kénitra** (short-turns included),
**Casablanca–Settat**, **Casablanca–El Jadida**, and **[Al
Bidaoui](https://fr.wikipedia.org/wiki/Al_Bidaoui)**: the airport shuttle's
own commercial brand since 2002, kept as its `route_short_name`. All routes
are bidirectional with `direction_id` set (0 = towards the line's terminal),
per GTFS best practices.

> Note: consumers that only support the basic GTFS enum can fold `1xx → 2`
> (rail) and `2xx → 3` (bus). The MobilityData canonical validator reports
> extended types as `unexpected_enum_value` warnings, this is expected.

## The approach

The feed was built from **publicly available ONCF timetable information**,
observed over one full week of circulation (Friday through Thursday, covering
every day-of-week variant: Sunday reductions, weekend-only coaches, the
Dakhla–Marrakech 24-hour overnight line…).

Because this is a POC, the observed week is treated as **representative of the
whole year**: each service's observed days collapse into weekly flags in
`calendar.txt`, valid for two years from generation. This deliberately ignores
holiday timetables (notably the Ramadan schedule, which ONCF publishes
separately) and seasonal adjustments, a production feed would need continuous
observation, which is exactly the kind of collaboration this POC hopes to
start.

Times are exact as published, including cross-midnight services expressed in
GTFS extended-hour notation (the Dakhla–Marrakech coach runs `22:00:00` →
`45:45:00`).

## Identifiers

Designed to interoperate with European/UIC tooling:

- **Two agencies.** Rail routes belong to ONCF with **`agency_id` = `0093`**,
  its official [RICS company code](https://uic.org/support-activities/it/rics)
  as registered with the UIC. Coach routes belong to **Supratours**
  (`agency_id` = `SUPRATOURS`): as a road operator it is not a UIC member and
  has no RICS code, so it carries a stable string id, inventing a numeric code
  would collide with the real registry. Rail routes keep the product brand
  (Al Boraq, Al Atlas, TNR) as `route_short_name` since ONCF has no route
  numbers; coach routes leave it empty and identify by origin–destination.
- **`stop_code`**: a generated 7-digit UIC-style station code: country prefix
  `93` (Morocco) + the internal ONCF station id, zero-padded to 5 digits.
  Example: Marrakech → `9300110`, Casa Voyageurs → `9300200`. These are
  *generated*, not official UIC assignments, but follow the UIC numbering
  scheme.
- **`stop_id`**: the raw ONCF station id, kept stable for traceability.

### Id construction

All ids are deterministic. Route and stop ids are stable by construction;
`S<nnnn>` service numbers are stable only for identical input data, a feed
regenerated from a different observation week may renumber them:

| id | pattern | example | reading |
|---|---|---|---|
| `route_id` | `<product>_<a>_<b>` | `10002_200_303` | product code + two station ids, sorted ascending; both directions share the route. For TNR the pair is the line's canonical termini (e.g. Al Bidaoui = `48_190_206`), so short-turn trips share their line's id |
| `service_id` | `S<nnnn>` | `S0013` | one per distinct (train number, stop pattern, times) combination; carries the weekday flags in `calendar.txt` |
| `trip_id` | `<train>_<service_id>` | `104_S0013` | commercial train number + its service |

Product codes are ONCF's own: `10002` Al Boraq, `58` Al Atlas, `48` TNR,
`1000` Supratours. The commercial train number riders see on boards ("Train
104", "N6110") is both the `trip_id` prefix and `trip_short_name`.

## Route colors

ONCF publishes no official color chart, so `route_color` was **sampled from the
operators' own visual identities** rather than invented:

| Product | Color | Sampled from |
|---|---|---|
| Al Boraq | `E82030` <img src="https://img.shields.io/badge/-%20-E82030" alt=""> | the official [Al Boraq logo](https://fr.wikipedia.org/wiki/Fichier:Al_Boraq.png) (red calligraphy; green secondary) |
| Al Atlas | `F87820` <img src="https://img.shields.io/badge/-%20-F87820" alt=""> | the [Al Atlas logo](https://commons.wikimedia.org/wiki/File:Al_Atlas_Logo.png) |
| TNR / Al Bidaoui | `4A20AA` <img src="https://img.shields.io/badge/-%20-4A20AA" alt=""> | ONCF's digital identity, the dominant color of its own booking site |
| Supratours | `E9C900` <img src="https://img.shields.io/badge/-%20-E9C900" alt=""> | the dominant sun gold of the Supratours logo (black text for contrast) |

`route_text_color` is white, except black on the Supratours gold. ONCF's
corporate orange was skipped for TNR because it is nearly identical to Al
Atlas's logo orange.

## Stop hierarchy

Stops form a proper GTFS hierarchy built with OpenStreetMap data:

- **Stations** (`location_type=1`) keep the ONCF code and UIC `stop_code`, every rail-served station is a parent.
- **Boarding platforms** (`location_type=0`) are children referenced by
  stop_times: `<code>_RAIL` sits on the **centroid of the station's OSM-mapped
  platforms** (61 of the 115 stations have them mapped; elsewhere it sits on the station
  point), and `<code>_COACH` exists where Supratours coaches call at the same
  railway station (Marrakech, Tanger Ville, Meknes, Fes): so train and coach
  boarding share one parent, which is exactly what makes future `transfers.txt`
  work precise.
- **Entrances** (`location_type=2`, `<code>_E<n>`) come from OSM entrance
  nodes **verified to lie on a `building=train_station` footprint**: a café
  door across the street cannot leak in. 25 entrances across 11 stations
  (Rabat Agdal alone has 6; Marrakech 4; Casa Voyageurs, Fes, Meknes, Rabat
  Ville and several smaller stations have theirs mapped).
- Coach-only roadside halts stay flat `location_type=0`: they are bays, not
  stations.
- Per-quay track assignment is **deliberately not modeled**: no public source
  says which platform a given train uses, so one generic boarding child per
  mode is honest; per-platform children would be invented data.

Note the per-train platform granularity in OSM Morocco is still growing, as mapping improves, regenerating the feed picks the improvements up
automatically.

## Geodata

### Shapes (rail geometry)

`shapes.txt` was generated by routing every rail trip over the real Moroccan
rail network from **OpenStreetMap**, fetched via Overpass:

```
[out:json][timeout:180];
area["ISO3166-1"="MA"][admin_level=2]->.a;
way["railway"~"^(rail|construction)$"](area.a);
out geom;
```

Each stop snaps to the nearest track node, consecutive stops are connected by
A\* shortest-path over the track graph, and the result is Douglas-Peucker
simplified to 10 m tolerance. One shape per distinct stop pattern; all 230
rail trips carry a shape. Coach trips deliberately carry none, a straight
line would be worse than nothing, and road routing was out of scope.

Fun fact this surfaced: Casa Voyageurs → Casa Port has no direct track chord, trains really do travel 9.9 km via the Aïn Sebaa junction for a 2.3 km
crow-fly hop, and the shapes reflect it.

All coordinates in the feed are rounded to **6 decimals** (~11 cm): more
digits would suggest an accuracy the data doesn't have.

### Station coordinates

Station coordinates came from three sources, in decreasing order of trust:

1. **Published ONCF data** where available and correct.
2. **OpenStreetMap** (`railway=station/halt`, `amenity=bus_station` via
   Overpass) for stations with missing or visibly wrong coordinates, including
   one findable only by its Arabic name (النواصر / Nouaceur).
3. **Manual satellite lookups on Google Maps** for stations wrong in both
   sources:

   | Station | Coordinates |
   |---|---|
   | Rabat Riad | 33.964067, -6.882898 |
   | Hassi Berkane | 34.868549, -2.903433 |
   | Tanger Ville | 35.770577, -5.785686 |
   | El Jadida | 33.218566, -8.510584 |
   | Msoun | 34.238855, -3.730622 |

   One roadside coach halt (Tichka, on the N1 in the Dakhla region) could not
   be verified anywhere and is interpolated between its timing neighbours, flagged here in the interest of honesty.

## Validation

The full [MobilityData canonical validator](https://github.com/MobilityData/gtfs-validator)
report ships in this repo: **[report.htm](report.htm)** (validator 8.0.1).
Result: **0 errors**, 131 warnings, 314 infos, and every remaining notice is
explained rather than accidental:

| notice | count | why it is expected |
|---|---|---|
| `unexpected_enum_value` | 64 | extended route types (101/102/109/202); the validator only knows the basic enum |
| `fast_travel_between_consecutive_stops` / `_far_stops` | 34 + 33 | Al Boraq legitimately runs ~250 km/h; the validator applies its "unknown type" 200 km/h threshold because of the extended types above |
| `service_extends_far_in_the_future` (info) | 314 | the deliberate 2-year validity window of this POC |

## Try it

The feed is directly usable in:

- **[MOTIS](https://github.com/motis-project/motis)**: drop the zip in your
  data directory and point `config.yml` at it.
- **[OpenTripPlanner](https://www.opentripplanner.org/)**: place the zip next
  to an OSM extract of Morocco and build a graph.

Ask either for Meknes → Marrakech and you'll get the real connections,
including the cross-platform change at Casa Voyageurs.

## Languages

`feed_lang` is `fr`, matching ONCF's primary customer-facing language.
`translations.txt` carries the **Arabic name of every station and platform** (192 entries covering all 115 locations)
(e.g. Marrakech → مراكش) plus English where it differs from French, both taken
from ONCF's own station reference data, not transliterated.

> ⚠️ **Reading translations.txt in a text editor:** Arabic is right-to-left,
> and the Unicode bidi algorithm visually reorders mixed-direction lines. A row
> stored as `stops,stop_name,ar,مراكش,110` can *render* as if the record id sat
> before the Arabic word, making the `translation` and `record_id` columns
> look swapped. **They are not.** The bytes are in spec order
> (`...,translation,record_id`), and any CSV parser or the validator reads them
> correctly. Trust a parser, not your eyes, when auditing this file.

## Attributions

`attributions.txt` credits ONCF (operator + authority) and Supratours
(operator); the feed itself is produced by this unofficial project, and says
so.

## Bicycles

`bikes_allowed` is set on every trip: **bicycles are not accepted on ONCF
trains** (all Al Boraq / Al Atlas / TNR trips = 2) **but travel in the luggage
hold of Supratours coaches** (= 1). Sources: traveller reports
([solidream.net](https://solidream.net/prendre-le-train-au-maroc-avec-des-velos/),
[r/Morocco](https://www.reddit.com/r/Morocco/comments/1kqybfq/transporting_my_bicycle_in_morocco/),
[Morocco travel tips](https://www.facebook.com/groups/moroccotraveltipsandrecommendations/posts/9137289866355973/))
and the [Supratours luggage FAQ](https://www.marrakechtickets.co.uk/faq-items/take-bicycle-surfboard-supratours-bus/).
Anecdotally a dismantled, bagged bike may be tolerated on trains as ordinary
luggage, the flag reflects the rule, not the tolerance.

## Transfers (documented, not modeled)

`transfers.txt` is deliberately absent, declaring minimum connection times
without on-site knowledge would be guesswork. For anyone wanting to add it,
the pertinent interchanges observed in the schedule data are:

| Hub | Connection | Note |
|---|---|---|
| Casa Voyageurs | rail ↔ rail (all products) | the network's main correspondence node; the source timetable plans connections here with 15 min+ waits |
| Kenitra | TNR ↔ Al Boraq | suburban-to-LGV handoff |
| Tanger Ville | Al Boraq ↔ Supratours | coaches to Tetouan/Martil/Fnideq depart from the station |
| Marrakech | Al Atlas ↔ Supratours | southbound coach network (Agadir, Essaouira, Ouarzazate, Dakhla) connects at the station |
| Agadir (Suprat.) | coach ↔ coach | southern coach interchange |

Anti-case worth knowing: **Casa Port and Casa Voyageurs are separate stations
2.3 km apart**: no walking transfer should be assumed between them.

## Fares (TNR only, Fares v2)

The feed carries **GTFS Fares v2** for the TNR suburban network only:
`networks.txt` + `route_networks.txt` (TNR lines), `areas.txt` +
`stop_areas.txt` (one area per TNR station), `fare_products.txt` (59 products, MAD) and `fare_leg_rules.txt`
(584 origin–destination rules, both classes, symmetric). Examples: Casa Port –
Kénitra 60 MAD in 2nd class / 100 MAD in 1st; Casa Port – Aéroport Mohammed V
60 / 80 MAD.

Why only TNR: its tariff is a **fixed grid**, verified identical across
different travel dates, so publishing it statically is honest. Al Boraq and
Al Atlas prices are **yield-managed** (advance-purchase "Yalla" fares varying
with date and demand); a static snapshot of a dynamic price would mislead, so
they are deliberately absent; routers will simply show no fare for them, which
is the truthful answer. Supratours coach fares were not modeled either.

Both classes are attached to each leg as alternative products; consumers that
understand Fares v2 (OTP, MOTIS) will display them as fare options. The
tariff grid is a snapshot as of August 2026 and would need updating if ONCF
revises its tariffs.

## Accessibility (wheelchair fields)

The feed carries `wheelchair_boarding` (stops) and `wheelchair_accessible`
(trips), filled **conservatively from published sources only**:

- **Accessible stations (`1`)**: the ten stations of ONCF's « Accès PMR »
  program ([launched 3 December
  2016](https://www.yabiladi.com/articles/details/48917/maroc-l-oncf-lance-service-pour.html)):
  Aéroport Med V, Casa Oasis, Casa Voyageurs, Casa Port, Aïn Sebaa, Mohammedia,
  Rabat Agdal, Rabat Ville, Salé, Kenitra, raised platforms, adapted routes,
  lifts, plus **Tanger Ville**, whose 2018 Al Boraq station was [designed for
  PMR needs](https://www.oncf.ma/fr/Al-boraq/Services/Services-en-gare).
- **Accessible trips (`1`)**: TNR trips running the Aéroport–Kenitra corridor
  (the axis explicitly equipped in the 2016 launch), and all **Al Boraq** trips:
  the fleet is Alstom Euroduplex-derived, which carries dedicated wheelchair
  spaces, serving only new PMR-designed stations. The onboard claim for Al Boraq
  is an informed inference from the rolling stock family plus [ONCF's
  accessibility policy](https://www.oncf.ma/fr/Voyageurs/Services/Personnes-a-mobilite-reduite);
  ONCF has not published an explicit per-train statement.
- **Unknown (empty)**: everything else, deliberately: Al Atlas runs
  Corail-derived stock and although PMR cars were announced in 2016 as being
  built locally by SCIF, which trains carry them is not publicly documented;
  Settat-axis TNR and Supratours coaches have no published accessibility
  information at all. Empty means "no information", safer for riders than a
  wrong yes or no.

ONCF's assistance service is bookable via the customer center (2255) with 24 h
notice, arriving 30 min before departure.

## Known data inconsistencies

Kept visible on purpose, a feed is only trustworthy if its rough edges are
documented:

- **Tichka (Supra)**: a roadside coach halt on the N1 in the Dakhla region.
  Absent from every geodata source consulted (official data, OSM, geocoders, one geocoder confidently returned the Tizi n'Tichka mountain pass, 1,300 km
  away). Its position is **interpolated between its timing neighbours**
  Lamhariz and El Argoub; expect an error of a few kilometres along the road.
- **Town-centroid coordinates**: a few stops could not be pinpointed to the
  actual station/stop and carry the coordinates of the locality instead:
  El Argoub (Supra), Boumalne, Fnideq (Supra). A handful of rural rail halts
  were hand-corrected from satellite imagery (see above); these three remain
  approximate.
- **El Jadida trains**: Wikipedia lists Casablanca–El Jadida as one of the
  four TNR lines, and the source timetable data agrees (its trains are tagged
  with the TNR product code), so the feed models it as a TNR line. Noted
  because some public materials present El Jadida services alongside
  long-distance trains; the feed follows the source data.
- **Agadir → Inezgane**: one coach leg timetabled at 1 minute for 7 km,
  exactly as published by the operator.
- **Rabat Riad**: newly served (December 2025); its presence in this feed
  matches the observed week and [Wikipedia's TNR
  page](https://fr.wikipedia.org/wiki/Train_navette_rapide).

## Known limitations

- Weekly pattern extrapolated from one week; holidays and Ramadan not modeled.
- A few Supratours coaches ran irregular patterns in the sample week; their
  weekday flags reflect what was observed.
- Fares only for TNR (fixed grid); long-distance fares are dynamic and unmodeled. Transfers documented but not modeled.
- Some rural halts carry town-centroid coordinates a few km from the actual
  stop.
- One source-data quirk kept as published: the Agadir → Inezgane coach leg is
  timetabled at 1 minute for 7 km.

## Why

I built this to **participate in my country's mobility**. Morocco has a
world-class rail network, Africa's first high-speed line, but its schedules
remain invisible to the routing apps and research tools the rest of the world
uses daily. A GTFS feed is the smallest missing piece with the biggest
leverage: it puts every ONCF train in reach of any journey planner on earth.

An open data vision can only make the Moroccan rail system more reachable and
more publicly available, for the travelers' benefit.

Worth knowing: **Google Maps already routes on the ONCF network.** A feed
exists somewhere, produced by somebody, but it is not public and therefore
cannot be used by researchers, open routing engines, or local developers.

This is a proof of concept, and I'd love it to become more than that. **I'm
open to collaboration**: and if official parties (ONCF, ministère du
Transport, agences de mobilité) are interested in making this real, I'd be
glad to help.

📫 **Contact:** omar.rhazal@gmail.com · [@orhazal](https://github.com/orhazal)

---

## License

**[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)** (see
[LICENSE](LICENSE)): not an arbitrary pick: the shapes and part of the stop
coordinates are derived from OpenStreetMap, whose ODbL share-alike terms carry
over to this database. Contains information © [OpenStreetMap
contributors](https://www.openstreetmap.org/copyright). `attributions.txt`
inside the feed credits ONCF, Supratours, this project, and OSM.

---

*Unofficial project. Not affiliated with or endorsed by ONCF. Timetable data
belongs to its respective owners; this feed is provided for research and
interoperability testing.*
