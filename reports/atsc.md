# ATSC (atsc.xml)

Made 2026-12-27 22:24 UTC from main [c08162d3](https://github.com/kevinrossnl/dvb-tuning/commit/c08162d3e11eed556eeca48489ac97d74afa70f2), run [52180319783](https://github.com/kevinrossnl/dvb-tuning/actions/runs/52180319783).

How atsc.xml was made in this run: its sources, the checks and what the numbers mean.

[The list](../formats/enigma2/atsc.xml) · [what changed](../CHANGES.md) · [every country](README.md#atsc)

| What | Now |
|---|---|
| Lists | 109 |
| Lines | 3299 |
| Last change | 2026-12-27: first version |
| Lines that wait to be removed | 0 |
| Not in the list, rows on the pages | 23 |

## ATSC (atsc.xml)

109 lists in 6 countries plus 3 lists for any country, 3299 transponders (start frequencies for a scan; enigma2 finds the rest through the network information). Sources: ca-ised, channel-plan, dtv-scan-tables, mx-ine, us-fcc, us-fcctvq. One open list is enough for a line here; lines of the same list from several sources are voted like satellite transponders.

Scan lists of every channel of a country: 6 lists, 242 transponders (BS-allchannelsscanlist, CA-allchannelsscanlist, DO-allchannelsscanlist, KR-allchannelsscanlist, MX-allchannelsscanlist, US-allchannelsscanlist). A choice to scan the whole country, no confirmation that a channel is in use: not compared with the complete official lists.

| Country | Lists | Transponders |
|---|---|---|
| Bahamas (BS) | 1 | 49 |
| Canada (CA) | 12 | 178 |
| Dominican Republic (DO) | 1 | 50 |
| South Korea (KR) | 2 | 195 |
| Mexico (MX) | 33 | 851 |
| United States (US) | 57 | 1569 |
| any country | 3 | 407 |

### ATSC: sources disagree (0)

None.

### ATSC: maintainers' corrections (0)

curated/atsc/corrections.json: corrections the maintainers made by hand, each with its reason and evidence ("add": a line as it should be, a vote of the source "maintainers' corrections" that outweighs all other sources; "remove": the matching lines are left out).

None.

### ATSC: kept for now (0)

Lines of the previous atsc.xml that their sources no longer give; they stay until they have been missing on 3 different days in a row (REMOVE_AFTER_DAYS).

None.

### ATSC: one file per source

| File | Lists | Transponders | Source | Licence |
|---|---|---|---|---|
| [sources/atsc/ca-ised.xml](../sources/atsc/ca-ised.xml) | 11 | 143 | [ISED, Spectrum Management System Authorization Data Extract, broadcast service (CSV in a zip)](https://open.canada.ca/data/en/dataset/508040d7-6fa9-46e4-afbc-aa61f3ca317e), feed atsc/ca-ised.json of the workflow cables-terrestrial-sources | Open Government Licence - Canada (open.canada.ca/en/open-government-licence-canada); Source: Innovation, Science and Economic Development Canada (ISED). Contains information licensed under the Open Government Licence - Canada |
| [sources/atsc/channel-plan.xml](../sources/atsc/channel-plan.xml) | 6 | 242 | [curated/atsc/plan.json](https://github.com/kevinrossnl/dvb-tuning/blob/main/curated/atsc/plan.json): the TV channels per country, each with its reference | GPL-2.0-or-later, the licence of this project |
| [sources/atsc/dtv-scan-tables.xml](../sources/atsc/dtv-scan-tables.xml) | 5 | 599 | [tvheadend/dtv-scan-tables](https://github.com/tvheadend/dtv-scan-tables) (branch tvheadend), atsc/: one file per provider or region | GPL-2.0, the licence of that repository |
| [sources/atsc/mx-ine.xml](../sources/atsc/mx-ine.xml) | 32 | 816 | [INE, national catalogue of radio stations and television channels (XLSX)](https://www.ine.mx/actores-politicos/administracion-tiempos-estado/catalogo-medios-aprobados/), feed atsc/mx-ine.json of the maintainers | no licence stated with the catalogue; only facts are taken; Source: Instituto Nacional Electoral (INE), Mexico, Catalogo Nacional de estaciones de radio y canales de television (ine.mx) |
| [sources/atsc/us-fcc.xml](../sources/atsc/us-fcc.xml) | 54 | 1177 | [FCC, public inspection files: licensed full-power and Class A television stations (JSON API)](https://publicfiles.fcc.gov/developer), feed atsc/us-fcc.json of the workflow cables-terrestrial-sources | free for everyone under the API terms of service of the FCC (fcc.gov/general/api-terms-service); the source must be named; Source: Federal Communications Commission, Public Inspection Files (publicfiles.fcc.gov) |
| [sources/atsc/us-fcctvq.xml](../sources/atsc/us-fcctvq.xml) | 56 | 1534 | [FCC, TV Query: every licensed television station, also low power and translators](https://www.fcc.gov/media/television/tv-query), feed atsc/us-fcctvq.json of the maintainers | station data of a US federal agency; no licence stated on the page; Source: Federal Communications Commission, TV Query (fcc.gov) |


### ATSC: age of the lists

The year in which the content of the lists last changed at the newest of their sources that has a date. It is never the day we read it. "Not known": no source says when, or it changed after the dates were last looked up. "Worked out": a list of every channel, made by this project.

| Last changed | Lists |
|---|---:|
| 2026 | 1 |
| 2020 | 1 |
| 2011 | 1 |
| 2005 | 2 |
| worked out | 5 |
| not known | 99 |

Old lists: 1, marked on the page of their country. Every source we name for them is more than 3 years without a change. Lists of every channel do not count.

### ATSC: what the lists are

Channels to scan, no transmitters: a country's list has every channel television may use there (curated/atsc/plan.json, with the reference per country), so it confirms nothing. The lists per state of the US and per province of Canada have the channels with a licensed station (docs/how-it-works/atsc.md). Cable (QAM-B, system Annex B): 4 lists (North America: cable HRC, scan list (QAM256); North America: cable IRC, scan list (QAM256); North America: cable Standard, scan list (QAM256); South Korea: cable, scan list (8VSB)).
ATSC 3.0 stations are left out: enigma2 knows only ATSC (8VSB) and QAM-B. A channel of the list can carry an ATSC 3.0 station; a scan then finds nothing there.

- United States: channels with only ATSC 3.0 stations, not in the lists per state: Connecticut 33; District of Columbia 33; Illinois 6, 11; Kentucky 8, 22; Massachusetts 27; Virginia 8.

- dtv-scan-tables: lists of a city with channels television no longer uses, left out: ca-AB-Calgary, ca-ON-Toronto, us-CA-Campbell, us-CO-Denver, us-MA-Boston, us-MI-Lansing, us-PA-Philadelphia.
- dtv-scan-tables: cities that are in the list of their state or province, no list of their own: us-CA-Mountain-View (United States: California, stations), us-CA-SF-Bay-Area (United States: California, stations), us-CA-San-Jose (United States: California, stations), us-ID-Boise (United States: Idaho, stations), us-WA-Seattle (United States: Washington, stations).
- dtv-scan-tables: channels outside the plan of the country, left out: 611 MHz (us-ATSC-center-frequencies-8VSB).


### ATSC: complete official lists (0)

A feed of an official list that covers every multiplex of its country (set per source) makes the lines that only the open lists (dtv-scan-tables) give in the regions it lists unconfirmed, when it voted in this run, was read at most 45 days ago (COMPLETE_FEED_MAX_AGE_DAYS), passes the guard against its baseline and is no list of one channel per site (unless its module declares fewer multiplexes in its country). They are left out of this run's result; a line of the previous file stays until it has been missing on REMOVE_AFTER_DAYS different days in a row ("kept for now" above). Regions the list does not know are not touched.

| Feed | Country | State | Read | Regions it lists | Lines unconfirmed |
|---|---|---|---|---|---|
| ca-ised | CA | not complete | 2026-12-26 | 11 | 0 |
| mx-ine | MX | not complete | 2026-12-24 | 32 | 0 |
| us-fcc | US | not complete | 2026-12-22 | 54 | 0 |
| us-fcctvq | US | not complete | 2026-12-26 | 56 | 0 |

## Output check: atsc.xml (0)

Errors stop the publication: a line outside 54-1002 MHz (channel 2 to the last cable channel).

None.

## Plausibility: atsc.xml (0)

Values of a line that can not exist together by the standards (dvbgen/plausibility.py). Impossible values are errors that stop the publication; the other checks are warnings only. Every line: "Check these lines" on the page of its country in reports/atsc/.

None.
