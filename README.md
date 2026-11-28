# Padişahlar Atlası / Atlas of the Ottoman Sultans: territorial changes 1299–1938

Version 1.20261128 (2026-11-28) · Website: https://padisahlaratlasi.com

Author: Oğuz Emre Öngel (ORCID [0009-0008-7464-5596](https://orcid.org/0009-0008-7464-5596))

## What this dataset is

A year-by-year record of the land territory of the Ottoman state (1299–1922) and of the
Republic of Turkey up to 1939, as used by the interactive atlas *Padişahlar Atlası* (Atlas of
the Ottoman Sultans). The territory is modelled as 125 historical regions ("zones"). Every gain or
loss of a region is dated to a year, attributed to a reign, described by the battle, campaign
or treaty that brought it, and linked to a source. Total land area for any year is obtained by
replaying these changes.

| File | Rows | Content |
|---|---|---|
| `territorial_changes.csv` | 282 | one row per gain (160) or loss (122) of a region |
| `area_by_year.csv` | 641 | total land area for every year 1299–1939 |
| `zones.geojson` | 125 features | geometry, names (5 languages) and area of each region |
| `events.csv` | 289 | battles, sieges, campaigns, naval battles, treaties and revolts |
| `sultans.csv` | 40 | one row per reign (36 sultans, 39 reigns, plus Atatürk's presidency) |

All files are UTF-8; CSV files use a comma separator and RFC 4180 quoting. They are generated
by `build/zenodo-paket.js` from the same data that builds the website.

## Methodology

**Regions.** The regions are built from Natural Earth 1:10m administrative boundaries (public
domain): each of about 2,000 modern provinces, governorates and islands in the area was assigned
by hand to the historical geography of Ottoman provinces (eyalet/sancak). Because administrative
units tile the land without gaps, regions have no gaps and real coastlines; the price is that
modern provinces do not follow historical borders exactly. Places that never came under Ottoman
rule (Najd, the Rub' al Khali, the deep Sahara, inner Sudan, Hadramawt, Venetian Dalmatia,
Habsburg Hungary) are left out. Large regions were split to the scale of events after
historians' reviews (e.g. Bithynia, Rum, Serbia, the Morea, the Aegean islands, Macedonia,
Albania, Dobruja, Hungary).

**Land-area measure.** Only land is measured: sea, inland water and "spheres of influence" are
not counted. For the regions that make up modern Turkey the value is the sum of actual
provincial areas (total 779,000 km², within 0.1% of the official 780,043 km²). For other regions
a historical estimate is used instead of modern provincial area, because in deserts modern
borders extend far beyond actual Ottoman control. Region areas are stored in thousands of km²
(the `area_km2` columns are therefore multiples of 1,000). The geometry in `zones.geojson` is
for display; its geodesic area is not the `area_km2` value.

**Dating rule.** A region is added in the year it actually came under Ottoman rule and removed
in the year it left Ottoman rule for good (an occupation that was never reversed, a declaration
of independence, vassalage broken in practice). A treaty year is used only where the treaty
itself brought the handover (Batumi 1878, Thessaly 1881). Places that passed to foreign
administration while remaining Ottoman on paper are removed when foreign rule began (Bosnia,
Cyprus and Bulgaria 1878, Egypt 1882, Crete 1898, the Dodecanese 1912). Temporary wartime
occupations later reversed are not removed. Within a year, gains are applied before losses.

**Vassal states.** States ruled by their own princes that paid tribute or supplied troops to the
Ottomans (Wallachia, Moldavia, the Crimean Khanate, Transylvania, the Balkan kingdoms and
lordships of the 14th–15th centuries, Byzantium, Ragusa) are not counted; a region is added in
the year it came under direct Ottoman administration. The North African provinces (Algiers,
Tunis, Tripoli), governed as beylerbeyliks, count as provinces.

**Results.** 531,000 km² in 1453; 4,736,000 km² in 1683; the largest extent,
5,260,000 km², in 1596 (the website rounds the peak to about 5.26 million km²
for 1590–1596). In 1922 the year curve gives 773,000 km²: it already includes Kars (1920) and
Antep (1921), retaken by the Ankara government and recorded under the Republic, so the final
territory of the last sultan in `sultans.csv` is 742,000 km²; the Republic reaches
779,000 km² with Hatay (1939). Comparative
studies give the Ottoman peak as about 5.2 million km² (1683; Taagepera 1997, p. 498). The often
repeated 19.9 million km² figure is not a land area and is not used.

**Sources.** Each change was first searched for in the *TDV İslâm Ansiklopedisi*
(islamansiklopedisi.org.tr): where the year and place of a change appear together in the
relevant sultan, event or region article, the change is linked to that article. Changes that
could not be supported this way were checked in academic works (İnalcık 1973, Imber 2002,
Ágoston & Masters 2009, Iorga 1908–1913, Kurşun 2018) with page numbers. Of the 282
changes, 267 are confirmed by a source for year and event, 7 are supported with a
one-year difference (Hijri–Gregorian conversion or treaty vs. actual event) and 8 have a date
disputed in the literature (the note explains which date was chosen). 0 changes have no
source. Event descriptions are original summaries written for the atlas from TDV articles.

**Known limitations.**
- What a source confirms is the year and the event of a change, not that every corner of the
  shaded region changed hands in that year; outlying fortresses may have fallen a few years
  earlier or later (e.g. İznik shares a region with Bursa and is counted from 1326, though taken
  in 1331).
- Region areas outside modern Turkey are historical estimates, rounded to 1,000 km².
- Region boundaries follow modern administrative units, not historical borders.
- `mechanism_derived` is not curated: it is the type of the event that the atlas links to the
  change's description (see below). 134 changes have no linked event and therefore no mechanism.
- 63 of 289 events have no map coordinates (mostly revolts and minor treaties).
- The interregnum (1402–1413) and the gap between the abolition of the sultanate and the
  Republic (1922–1923) are attributed in `area_by_year.csv` to the last ruler, with `interregnum = 1`.

## Column dictionary

### territorial_changes.csv
| Column | Meaning |
|---|---|
| change_id | key `zone\|year\|+` (gain) or `zone\|year\|-` (loss), as used by the website |
| year | year of the change |
| change | `gain` or `loss` |
| zone_id, zone_name_tr, zone_name_en | region (see `zones.geojson`) |
| area_km2 | land area of the region, km² |
| sultan_no | sultan number 1–36 (a sultan with two reigns has one number); empty for the Republic |
| sultan_tr, sultan_en | ruler in whose reign the change is recorded |
| reign_start, reign_end | years of that reign |
| event_text_tr, event_text_en | the atlas's description of how the region was gained or lost |
| linked_event_ids | ids in `events.csv` that the atlas links from the description (`;`-separated) |
| mechanism_derived | type of the linked event closest in year: battle, siege, naval battle, campaign, treaty, revolt, event |
| source_status | `confirmed`, `one_year_difference`, `date_disputed` or `none` |
| source_tdv_article, source_tdv_url | supporting TDV İslâm Ansiklopedisi article |
| source_other | supporting academic works with page numbers |
| source_note_tr, source_note_en | note on the source or on a disputed date |

### area_by_year.csv
| Column | Meaning |
|---|---|
| year | 1299–1939 |
| area_km2 | total land area held in that year (after that year's changes), km² |
| zones_held | number of regions held |
| ruler_tr, ruler_en | reigning sultan (or president) |
| interregnum | 1 if the year falls after the end of that ruler's reign (see limitations) |

### zones.geojson
FeatureCollection of MultiPolygons in WGS84 longitude/latitude (RFC 7946 ring order). Properties:
`id`, `name_tr`, `name_en`, `name_de`, `name_fr`, `name_ar`, `area_km2`. Coordinates are
quantised to 1/60°.

### events.csv
| Column | Meaning |
|---|---|
| id | event id (the id used by the website's data) |
| name_tr, name_en | event name |
| type, type_tr | battle, siege, naval battle, campaign, treaty, revolt, event |
| year | year (empty where unknown) |
| sultan_no, sultan_tr, sultan_en | reign in which the event is recorded |
| lat, lon | map position in WGS84 decimal degrees, where the atlas plots the event |
| opponent_tr, opponent_en | opposing party |
| source_url | TDV İslâm Ansiklopedisi or academic source of the event card, where given |

### sultans.csv
| Column | Meaning |
|---|---|
| reign_seq | order of the reign (1–40) |
| sultan_no | sultan number 1–36; empty for the president |
| name_tr, name_en, epithet_tr, epithet_en | name and epithet |
| title | bey, sultan or president |
| reign_start, reign_end | years |
| birth_year, birth_approx, death_year | birth_approx = 1 if the birth year is approximate |
| area_at_accession_km2 | area held when the reign began |
| area_at_end_km2 | area after all changes recorded for the reign |
| peak_area_km2 | largest yearly area during the reign |
| gains, losses | number of changes recorded for the reign |

## Version

1.20261128 — generated on 2026-11-28 from the website data of the same date.

## How this dataset was made

The data were compiled from the TDV İslâm Ansiklopedisi and academic works with the assistance of an AI model (Claude, Anthropic) and reviewed by the author. Every territorial change carries its source link, so each record can be checked independently.

## How to cite

Öngel, O. E. (2026). *Padişahlar Atlası / Atlas of the Ottoman Sultans: territorial changes 1299–1938* (Version 1.20261128) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24258906

Website: https://padisahlaratlasi.com

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0) — https://creativecommons.org/licenses/by/4.0/
Third-party material: region geometry derives from Natural Earth (public domain). The dataset contains
references to TDV İslâm Ansiklopedisi articles (titles and links), not their text.

## Türkçe özet

Bu veri seti, Padişahlar Atlası'nın (https://padisahlaratlasi.com) toprak verisidir: Osmanlı Devleti'nin 1299–1922
arasındaki (ve Cumhuriyet'in 1939'a kadarki) kara toprağı 125 tarihî bölge üzerinden, yıl yıl.
282 toprak değişiminin her biri yıla, padişaha, onu getiren savaş/antlaşmaya ve kaynağa (öncelikle
TDV İslâm Ansiklopedisi) bağlıdır. Ölçü yalnız kara alanıdır (deniz ve "nüfuz alanı" sayılmaz).
Dosyalar: toprak değişimleri, yıllara göre toplam alan, bölge geometrisi (GeoJSON), savaş ve
antlaşmalar, padişahlar. Sürüm 1.20261128. Lisans: CC BY 4.0.

Veriler TDV İslâm Ansiklopedisi ve akademik kaynaklardan, yapay zekâ (Claude, Anthropic) desteğiyle derlenmiş ve yazar tarafından denetlenmiştir. Her toprak değişimi kaynak bağlantısını taşır; her kayıt bağımsız olarak doğrulanabilir.
