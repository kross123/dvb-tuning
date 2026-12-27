# Satellite: one satellites.xml per source

One file per source: every line of that source the generator read, with the values as the source gives them, positions aligned like the combined satellites.xml and the satellite names of that source. Each passes the same enigma2 reading check as the combined file before it is published. The first lines of each file name the source and its licence.

| File | Source | Licence |
|---|---|---|
| [kingofsat.xml](kingofsat.xml) | the feed `inputs/feeds/kingofsat.json`: transponder values the maintainers take from the public website kingofsat.net | the terms of kingofsat.net apply to its data; the transponder parameters are shared as facts |
| [lyngsat.xml](lyngsat.xml) | the feed `inputs/feeds/lyngsat.json`: transponder values the maintainers take from the public website lyngsat.com | the terms of lyngsat.com apply to its data; the transponder parameters are shared as facts |
| [sat-si.xml](sat-si.xml) | the feed `inputs/feeds/sat-si.json`: the transponder lists satellite operators broadcast themselves, unencrypted (per transponder its own row in the NIT, the NIT of SES, FastScan of M7 Group), read with a receiver | service information broadcast in the clear (ETSI EN 300 468); the transponder parameters are shared as facts |
| [settings-openpli-community.xml](settings-openpli-community.xml) | [HansSettings](https://gitlab.openpli.org/openpli/hanssettings), the lamedb of e2_hanssettings_9e_13e_19e_23e_28e_AND_rotating | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), by HansSettings: attribution required, no commercial use |
