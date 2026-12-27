# How complete are the lists

Made 2026-12-27 22:24 UTC from main [c08162d3](https://github.com/kevinrossnl/dvb-tuning/commit/c08162d3e11eed556eeca48489ac97d74afa70f2), run [52180319783](https://github.com/kevinrossnl/dvb-tuning/actions/runs/52180319783).

Which part of the lists an official source confirms, and which part was measured on the air or the cable. The rest comes only from open lists.

| List | Lines | Official source | Measured | Both | Only open lists | With an official source | Countries with an official source |
|---|---:|---:|---:|---:|---:|---|---|
| [Satellite](satellites.md) | 3354 | none exists | 234 (6%) | - | 3114 (92%) | - | - |
| [Terrestrial](terrestrial.md) | 9565 | 9452 (98%) | 0 | 0 | 112 (1%) | 1287 of 1303 regions | 62 of 83 |
| [Cable](cables.md) | 4195 | 1595 (38%) | 0 | 0 | 2600 (61%) | 85 of 152 providers | 21 of 34 |
| [ATSC](atsc.md) | 2650 | 2493 (94%) | 0 | 0 | 157 (5%) | 99 of 100 lists | 3 of 6 |

- **Satellite:** 6 lines have no source in this run and wait to be removed.
- **Terrestrial:** 1 lines have no source in this run and wait to be removed.
- **Cable:** 30 of the 1595 confirmed lines are only the start frequency of a provider. 29 of the 85 providers with an official source have nothing more, and so have 10 of the 21 countries.

## How this is counted

- **Confirmed** (*Official source*): a regulator, network operator or provider lists the line itself. It does not mean that every
  channel is in the list: nobody can count what is missing.
- **Measured**: a receiver scan has the line, or a list that is broadcast in the signal itself. *Both*: also an official source.
- **Only open lists**: neither of the two. The line can be right, but only lists made by volunteers or websites have it.
- **Not counted**: the lists for any country, and in the lines and regions also the lists "all channels" of a country. A country where only
  such a list has an official source does count as a country with one.
- **Measured** is only a total here for terrestrial, cable and ATSC. So a country below without an official source can still have
  measured lines. Which ones is in [provenance/](../provenance/), as a number of receivers.
- Percentages are rounded down.

## What the status means

| Status | Meaning |
|---|---|
| complete | an official source confirms every line, and it says that it names every multiplex at its transmitters |
| all lines confirmed | an official source confirms every line, but a channel can be missing |
| partly | an official source confirms some of the lines |
| only a country list | the official source names channels of the country, without their regions |
| start values only | the provider only publishes the start frequency for a scan; its other lines are not confirmed |
| waiting for the first reading | an official source is known, but this run had no reading of it |
| no official source | no official source is in use |

## Satellite

There are no official lists of transponders. Two other things say how sure a line is: a measurement of the signal, and a second independent source.

| Lines | Number |
|---|---:|
| measured | 234 (6%) |
| - in a list the operator broadcasts itself (`sat-si`) | 232 |
| - received by a receiver | 233 |
| two or more independent sources | 1278 (38%) |
| only one source | 2070 (61%) |

A measured line can also have two or more sources. All receivers together count as one source.

| Positions | Number |
|---|---:|
| every line has two or more sources | 8 |
| some lines have only one source | 51 |
| every line has only one source | 88 |
| all positions | 147 |

### Positions with the most lines of only one source

| Position | Lines | Measured | Two or more sources | Only one source |
|---|---:|---:|---:|---:|
| [70.0W](satellites/70.0w.md) | 97 | 0 | 0 | 97 |
| [83.0E](satellites/83.0e.md) | 81 | 0 | 0 | 81 |
| [116.9W](satellites/116.9w.md) | 75 | 0 | 0 | 75 |
| [93.5E](satellites/93.5e.md) | 69 | 0 | 0 | 69 |
| [108.1E](satellites/108.1e.md) | 65 | 0 | 0 | 65 |
| [119.0W](satellites/119.0w.md) | 60 | 0 | 0 | 60 |
| [91.5E](satellites/91.5e.md) | 56 | 0 | 0 | 56 |
| [75.0W](satellites/75.0w.md) | 49 | 0 | 0 | 49 |
| [40.0E](satellites/40.0e.md) | 50 | 0 | 3 | 47 |
| [115.5E](satellites/115.5e.md) | 46 | 0 | 0 | 46 |
| [43.1W](satellites/43.1w.md) | 46 | 0 | 0 | 46 |
| [125.0E](satellites/125.0e.md) | 45 | 0 | 0 | 44 |
| [22.0W](satellites/22.0w.md) | 45 | 0 | 9 | 36 |
| [61.5W](satellites/61.5w.md) | 36 | 0 | 0 | 36 |
| [65.1W](satellites/65.1w.md) | 36 | 0 | 0 | 36 |

Every position is in [completeness.json](../metadata/completeness.json).

## Terrestrial

| Country | Regions | With an official source | Lines | Confirmed | Status | Official sources |
|---|---:|---:|---:|---:|---|---|
| [Australia](terrestrial/au.md) | 9 | 9 | 285 | 282 (98%) | partly | au-acma |
| [Austria](terrestrial/at.md) | 9 | 9 | 62 | 62 (100%) | all lines confirmed | at-rtr |
| [Belarus](terrestrial/by.md) | 12 | 12 | 121 | 121 (100%) | all lines confirmed | by-beltelecom |
| [Belgium](terrestrial/be.md) | 0 | 0 | 0 | 1 in the country list | only a country list | be-rtbf |
| [Bulgaria](terrestrial/bg.md) | 12 | 12 | 13 | 13 (100%) | all lines confirmed | bg-vivacom |
| [Colombia](terrestrial/co.md) | 33 | 33 | 474 | 474 (100%) | all lines confirmed | co-ane |
| [Croatia](terrestrial/hr.md) | 11 | 11 | 20 | 20 (100%) | all lines confirmed | hr-hakom |
| [Cyprus](terrestrial/cy.md) | 3 | 3 | 8 | 8 (100%) | all lines confirmed | cy-cybc, cy-dvbt2 |
| [Czechia](terrestrial/cz.md) | 28 | 28 | 255 | 255 (100%) | all lines confirmed | cz-ctu |
| [Denmark](terrestrial/dk.md) | 46 | 46 | 230 | 230 (100%) | all lines confirmed | dk-digst |
| [Estonia](terrestrial/ee.md) | 34 | 34 | 105 | 105 (100%) | all lines confirmed | ee-levira |
| [Finland](terrestrial/fi.md) | 18 | 18 | 254 | 250 (98%) | partly | fi-traficom |
| [France](terrestrial/fr.md) | 58 | 58 | 395 | 395 (100%) | all lines confirmed | fr-arcom |
| [French Guiana](terrestrial/gf.md) | 2 | 2 | 4 | 4 (100%) | all lines confirmed | fr-jorf |
| [French Polynesia](terrestrial/pf.md) | 7 | 7 | 35 | 35 (100%) | all lines confirmed | fr-jorf |
| [Georgia](terrestrial/ge.md) | 14 | 14 | 73 | 73 (100%) | all lines confirmed | ge-comcom |
| [Germany](terrestrial/de.md) | 77 | 77 | 569 | 569 (100%) | all lines confirmed | de-dvbt2hd |
| [Gibraltar](terrestrial/gi.md) | 0 | 0 | 0 | 1 in the country list | only a country list | gi-freeview |
| [Greece](terrestrial/gr.md) | 31 | 31 | 220 | 220 (100%) | all lines confirmed | gr-fek |
| [Guadeloupe](terrestrial/gp.md) | 2 | 2 | 4 | 4 (100%) | all lines confirmed | fr-jorf |
| [Hungary](terrestrial/hu.md) | 33 | 33 | 255 | 255 (100%) | complete | hu-nmhh |
| [Iceland](terrestrial/is.md) | 6 | 6 | 59 | 59 (100%) | all lines confirmed | is-fjarskiptastofa |
| [Indonesia](terrestrial/id.md) | 34 | 34 | 624 | 624 (100%) | all lines confirmed | id-komdigi |
| [Ireland](terrestrial/ie.md) | 66 | 66 | 132 | 132 (100%) | complete | ie-2rn |
| [Italy](terrestrial/it.md) | 42 | 42 | 534 | 534 (100%) | all lines confirmed | it-agcom |
| [Kosovo](terrestrial/xk.md) | 0 | 0 | 0 | 7 in the country list | only a country list | xk-ratel |
| [Latvia](terrestrial/lv.md) | 21 | 21 | 72 | 71 (98%) | partly | lv-lvrtc |
| [Lesotho](terrestrial/ls.md) | 10 | 10 | 10 | 10 (100%) | all lines confirmed | ls-lca |
| [Lithuania](terrestrial/lt.md) | 10 | 10 | 53 | 53 (100%) | all lines confirmed | lt-rrt |
| [Luxembourg](terrestrial/lu.md) | 0 | 0 | 0 | 1 in the country list | only a country list | lu-ilr |
| [Martinique](terrestrial/mq.md) | 4 | 4 | 9 | 9 (100%) | all lines confirmed | fr-jorf |
| [Mayotte](terrestrial/yt.md) | 1 | 1 | 2 | 2 (100%) | all lines confirmed | fr-jorf |
| [Morocco](terrestrial/ma.md) | 35 | 35 | 72 | 72 (100%) | all lines confirmed | ma-haca |
| [Namibia](terrestrial/na.md) | 59 | 59 | 172 | 172 (100%) | all lines confirmed | na-cran |
| [Netherlands](terrestrial/nl.md) | 12 | 12 | 85 | 85 (100%) | complete | nl-rdi |
| [New Caledonia](terrestrial/nc.md) | 2 | 2 | 4 | 4 (100%) | all lines confirmed | fr-jorf |
| [New Zealand](terrestrial/nz.md) | 25 | 25 | 132 | 132 (100%) | complete | nz-rsm |
| [Norway](terrestrial/no.md) | 59 | 59 | 458 | 458 (100%) | all lines confirmed | no-ntv |
| [Poland](terrestrial/pl.md) | 16 | 16 | 206 | 206 (100%) | complete | pl-uke |
| [Portugal](terrestrial/pt.md) | 1 | 1 | 16 | 16 (100%) | all lines confirmed | pt-meo |
| [Romania](terrestrial/ro.md) | 40 | 40 | 76 | 76 (100%) | all lines confirmed | ro-radiocom |
| [Russia](terrestrial/ru.md) | 81 | 81 | 993 | 992 (99%) | partly | ru-rtrs |
| [Réunion](terrestrial/re.md) | 2 | 2 | 4 | 4 (100%) | all lines confirmed | fr-jorf |
| [Saint Barthélemy](terrestrial/bl.md) | 0 | 0 | 0 | 1 in the country list | only a country list | fr-jorf |
| [Saint Martin](terrestrial/mf.md) | 0 | 0 | 0 | 2 in the country list | only a country list | fr-jorf |
| [Saint Pierre and Miquelon](terrestrial/pm.md) | 1 | 1 | 2 | 2 (100%) | all lines confirmed | fr-jorf |
| [Serbia](terrestrial/rs.md) | 14 | 14 | 84 | 84 (100%) | all lines confirmed | rs-ratel |
| [Slovakia](terrestrial/sk.md) | 32 | 32 | 210 | 200 (95%) | partly | sk-teleoff |
| [Slovenia](terrestrial/si.md) | 3 | 3 | 10 | 10 (100%) | all lines confirmed | si-rtvslo |
| [South Africa](terrestrial/za.md) | 10 | 9 | 48 | 46 (95%) | partly | za-icasa |
| [Spain](terrestrial/es.md) | 52 | 52 | 834 | 817 (97%) | partly | es-mtdfp, es-mtdfpregional |
| [Sweden](terrestrial/se.md) | 21 | 21 | 225 | 225 (100%) | complete | se-teracom |
| [Switzerland](terrestrial/ch.md) | 3 | 3 | 4 | 4 (100%) | all lines confirmed | ch-bakom |
| [Taiwan](terrestrial/tw.md) | 0 | 0 | 0 | 6 in the country list | only a country list | tw-moda |
| [Tunisia](terrestrial/tn.md) | 20 | 20 | 73 | 73 (100%) | all lines confirmed | tn-ont |
| [United Kingdom](terrestrial/gb.md) | 97 | 97 | 643 | 643 (100%) | complete | gb-ofcom |
| [Uzbekistan](terrestrial/uz.md) | 13 | 13 | 88 | 88 (100%) | all lines confirmed | uz-uzdtv |
| [Vietnam](terrestrial/vn.md) | 9 | 5 | 91 | 72 (79%) | partly | vn-mst |
| [Wallis and Futuna](terrestrial/wf.md) | 0 | 0 | 0 | 7 in the country list | only a country list | fr-jorf |
| [Western Sahara](terrestrial/eh.md) | 4 | 4 | 8 | 8 (100%) | all lines confirmed | ma-haca |
| [Zimbabwe](terrestrial/zw.md) | 48 | 48 | 94 | 94 (100%) | all lines confirmed | zw-baz |
| [Åland Islands](terrestrial/ax.md) | 0 | 0 | 0 | 2 in the country list | only a country list | ax-artv |

### Terrestrial: waiting for the first reading

An official source is known, but this run had no reading of it.

| Country | Official source | Status of the country now |
|---|---|---|
| Thailand | th-nbtc | waiting for the first reading |

### Terrestrial: no official source

| Country | Regions | Lines |
|---|---:|---:|
| [Albania](terrestrial/al.md) | only the scan list | - |
| [Andorra](terrestrial/ad.md) | 1 | 4 |
| [Armenia](terrestrial/am.md) | only the scan list | - |
| [Azerbaijan](terrestrial/az.md) | only the scan list | - |
| [Bosnia and Herzegovina](terrestrial/ba.md) | only the scan list | - |
| [Faroe Islands](terrestrial/fo.md) | only the scan list | - |
| [Iran](terrestrial/ir.md) | 2 | 9 |
| [Israel](terrestrial/il.md) | only the scan list | - |
| [Kenya](terrestrial/ke.md) | 1 | 12 |
| [Liechtenstein](terrestrial/li.md) | only the scan list | - |
| [Malta](terrestrial/mt.md) | only the scan list | - |
| [Moldova](terrestrial/md.md) | only the scan list | - |
| [Monaco](terrestrial/mc.md) | only the scan list | - |
| [Montenegro](terrestrial/me.md) | only the scan list | - |
| [North Macedonia](terrestrial/mk.md) | only the scan list | - |
| [San Marino](terrestrial/sm.md) | only the scan list | - |
| [Turkey](terrestrial/tr.md) | only the scan list | - |
| [Uganda](terrestrial/ug.md) | only the scan list | - |
| [Ukraine](terrestrial/ua.md) | 7 | 31 |
| [Vatican City](terrestrial/va.md) | only the scan list | - |

## Cable

| Country | Providers | With an official source | Lines | Confirmed | Status | Official sources |
|---|---:|---:|---:|---:|---|---|
| [Austria](cables/at.md) | 20 | 13 | 208 | 59 (28%) + 10 start values | partly | at-kabelplus, at-kufnet, at-magenta, at-rkm, at-salzburgag |
| [Belgium](cables/be.md) | 4 | 2 | 427 | 3 start values | start values only | be-telenet, be-telenetcompact, be-voo |
| [Bulgaria](cables/bg.md) | 1 | 1 | 1 | 1 start value | start values only | bg-vivacomcable |
| [Denmark](cables/dk.md) | 8 | 3 | 49 | 3 start values | start values only | dk-aura, dk-glenten, dk-jordrup |
| [Estonia](cables/ee.md) | 2 | 1 | 49 | 22 (44%) | partly | ee-elisa |
| [Finland](cables/fi.md) | 21 | 12 | 594 | 412 (69%) | partly | fi-elisa, fi-kaisanet, fi-lounea, fi-mpy, fi-telia |
| [Germany](cables/de.md) | 32 | 15 | 1018 | 531 (52%) | partly | de-barmstedt, de-dachau, de-dittersdorf, de-engen, de-komro, de-mdcc, de-netcologne, de-oschatz, de-pyur, de-rftkabel, de-rkom, de-wilhelmtel |
| [Hungary](cables/hu.md) | 3 | 2 | 22 | 2 start values | start values only | hu-one, hu-tarr |
| [Liechtenstein](cables/li.md) | 1 | 1 | 31 | 31 (100%) | all lines confirmed | li-dorfnetz |
| [Lithuania](cables/lt.md) | 2 | 2 | 2 | 2 start values | start values only | lt-balticum, lt-balticumregion |
| [Moldova](cables/md.md) | 1 | 1 | 23 | 23 (100%) | all lines confirmed | md-idc |
| [Monaco](cables/mc.md) | 1 | 1 | 1 | 1 start value | start values only | mc-monacotelecom |
| [Netherlands](cables/nl.md) | 3 | 1 | 745 | 1 start value | start values only | nl-ziggo |
| [North Macedonia](cables/mk.md) | 17 | 17 | 370 | 303 (81%) | partly | mk-telekabel |
| [Poland](cables/pl.md) | 2 | 2 | 33 | 32 (96%) + 1 start value | partly | pl-toya, pl-zwmedia |
| [Romania](cables/ro.md) | 3 | 1 | 76 | 1 start value | start values only | ro-digi |
| [Slovenia](cables/si.md) | 1 | 1 | 1 | 1 start value | start values only | si-telemach |
| [Sweden](cables/se.md) | 3 | 1 | 46 | 1 start value | start values only | se-koping |
| [Switzerland](cables/ch.md) | 13 | 6 | 206 | 114 (55%) + 3 start values | partly | ch-breitband, ch-leucom, ch-quickline |
| [Ukraine](cables/ua.md) | 1 | 1 | 6 | 6 (100%) | all lines confirmed | ua-maxnet |
| [Åland Islands](cables/ax.md) | 1 | 1 | 32 | 32 (100%) | all lines confirmed | ax-alcom |

### Cable: no official source

| Country | Providers | Lines |
|---|---:|---:|
| [Brazil](cables/br.md) | 1 | 1 |
| [Croatia](cables/hr.md) | 1 | 39 |
| [Czechia](cables/cz.md) | 2 | 44 |
| [France](cables/fr.md) | 1 | 39 |
| [Ireland](cables/ie.md) | only the scan list | - |
| [Israel](cables/il.md) | only the scan list | - |
| [Luxembourg](cables/lu.md) | 1 | 16 |
| [Norway](cables/no.md) | 2 | 33 |
| [Portugal](cables/pt.md) | 1 | 25 |
| [Slovakia](cables/sk.md) | 1 | 29 |
| [Spain](cables/es.md) | 1 | 14 |
| [United Kingdom](cables/gb.md) | only the scan list | - |
| [Vietnam](cables/vn.md) | 1 | 15 |

## ATSC

| Country | Lists | With an official source | Lines | Confirmed | Status | Official sources |
|---|---:|---:|---:|---:|---|---|
| [Canada](atsc/ca.md) | 11 | 11 | 143 | 143 (100%) | all lines confirmed | ca-ised |
| [Mexico](atsc/mx.md) | 32 | 32 | 816 | 816 (100%) | all lines confirmed | mx-ine |
| [United States](atsc/us.md) | 56 | 56 | 1534 | 1534 (100%) | all lines confirmed | us-fcc, us-fcctvq |

### ATSC: no official source

| Country | Lists | Lines |
|---|---:|---:|
| [Bahamas](atsc/bs.md) | only the scan list | - |
| [Dominican Republic](atsc/do.md) | only the scan list | - |
| [South Korea](atsc/kr.md) | 1 | 157 |
