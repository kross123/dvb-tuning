# ATSC: one atsc.xml per source

One file per source: every network of that source as the generator read it, in the layout of the combined atsc.xml. Each passes the same enigma2 reading check as the combined file before it is published. The first lines of each file name the source and its licence.

| File | Source | Licence |
|---|---|---|
| [ca-ised.xml](ca-ised.xml) | [ISED, Spectrum Management System Authorization Data Extract, broadcast service (CSV in a zip)](https://open.canada.ca/data/en/dataset/508040d7-6fa9-46e4-afbc-aa61f3ca317e) | Open Government Licence - Canada (open.canada.ca/en/open-government-licence-canada); Source: Innovation, Science and Economic Development Canada (ISED). Contains information licensed under the Open Government Licence - Canada |
| [channel-plan.xml](channel-plan.xml) | [curated/atsc/plan.json](https://github.com/kevinrossnl/dvb-tuning/blob/main/curated/atsc/plan.json): the TV channels per country, each with its reference | GPL-2.0-or-later, the licence of this project |
| [dtv-scan-tables.xml](dtv-scan-tables.xml) | [tvheadend/dtv-scan-tables](https://github.com/tvheadend/dtv-scan-tables) (branch tvheadend), atsc/: one file per provider or region | GPL-2.0, the licence of that repository |
| [mx-ine.xml](mx-ine.xml) | [INE, national catalogue of radio stations and television channels (XLSX)](https://www.ine.mx/actores-politicos/administracion-tiempos-estado/catalogo-medios-aprobados/) | no licence stated with the catalogue; only facts are taken; Source: Instituto Nacional Electoral (INE), Mexico, Catalogo Nacional de estaciones de radio y canales de television (ine.mx) |
| [us-fcc.xml](us-fcc.xml) | [FCC, public inspection files: licensed full-power and Class A television stations (JSON API)](https://publicfiles.fcc.gov/developer) | free for everyone under the API terms of service of the FCC (fcc.gov/general/api-terms-service); the source must be named; Source: Federal Communications Commission, Public Inspection Files (publicfiles.fcc.gov) |
| [us-fcctvq.xml](us-fcctvq.xml) | [FCC, TV Query: every licensed television station, also low power and translators](https://www.fcc.gov/media/television/tv-query) | station data of a US federal agency; no licence stated on the page; Source: Federal Communications Commission, TV Query (fcc.gov) |
