# DVB lists: satellites, cable, terrestrial and ATSC

Made 2026-12-27 22:24 UTC from main [c08162d3](https://github.com/kevinrossnl/dvb-tuning/commit/c08162d3e11eed556eeca48489ac97d74afa70f2), run [52180319783](https://github.com/kevinrossnl/dvb-tuning/actions/runs/52180319783).
These lists tell a receiver where to search for channels. They are made from open lists, official sources and receiver scans.

| List | Entries | Lines | Last change |
|---|---|---|---|
| [satellites.xml](formats/enigma2/satellites.xml) | 211 positions | 3354 | 2026-12-27: 16 lines new, 4 lines changed |
| [cables.xml](formats/enigma2/cables.xml) | 174 providers | 10999 | 2026-12-27: first version |
| [terrestrial.xml](formats/enigma2/terrestrial.xml) | 1443 regions | 14276 | this run: 1 region changed |
| [atsc.xml](formats/enigma2/atsc.xml) | 109 lists | 3299 | 2026-12-27: first version |

What changed: [CHANGES.md](CHANGES.md). Every older version: the [history](https://github.com/kevinrossnl/dvb-tuning/tree/history) branch.

## Formats

The same lists for other receivers, programs and meters. What is in each folder: [formats/](formats/README.md).

| Format | What for | All in one file |
|---|---|---|
| [enigma2](formats/enigma2/) | For receivers with enigma2: the lists above, and the same per country and position | the files above |
| [dvbv5](formats/dvbv5/) | For Linux DVB programs: dvbv5-scan, TVHeadend, VDR | [dvbv5.tar.gz](formats/dvbv5/dvbv5.tar.gz) |
| [Neutrino](formats/neutrino/) | For receivers with Neutrino | [neutrino.tar.gz](formats/neutrino/neutrino.tar.gz) |
| [VDR](formats/vdr/) | channels.conf files for VDR | [vdr.tar.gz](formats/vdr/vdr.tar.gz) |
| [DVBViewer/TransEdit](formats/dvbviewer/) | For DVBViewer and TransEdit on Windows | [dvbviewer.tar.gz](formats/dvbviewer/dvbviewer.tar.gz) |
| [Kaffeine](formats/kaffeine/) | Scan data for Kaffeine on Linux | [kaffeine.tar.gz](formats/kaffeine/kaffeine.tar.gz) |
| [Satlink ST-6986](formats/satlink/) | EXPERIMENTAL, for the satellite meter Satlink ST-6986: read its README before you load it | [satlink.tar.gz](formats/satlink/satlink.tar.gz) |
| [Satlook Micro](formats/satlook/) | EXPERIMENTAL, for the satellite meters Satlook Micro+, G2 and HD: read its README before you load it | [satlook.tar.gz](formats/satlook/satlook.tar.gz) |

## I am looking for...

| Question | Go to |
|---|---|
| the list for my receiver, program or meter | [Formats](#formats) |
| everything about my country or satellite | the links below, or [reports/](reports/README.md) |
| why a line is in the list, or not | the report of that country or position |
| which source gave a value | [provenance/](provenance/) |
| how complete the lists are | [reports/completeness.md](reports/completeness.md) |
| where a removed region went | [CHANGES.md](CHANGES.md) |
| who the sources are, and their terms | [SOURCES.md](SOURCES.md) |
| how to report a mistake | [open an issue](https://github.com/kevinrossnl/dvb-tuning/issues/new/choose) |

## Needs attention

| What | Since | Effect |
|---|---|---|
| th-nbtc: not delivered | - | their countries rest on other sources |
| 37.5W: 2 different satellite names: NSS 10 at 37.5W C (-376); Telstar 11N at 37.5W Ku (-375) | - | none, a warning |
| 8 lines wait to be removed: 6 satellite, 2 terrestrial | 2026-12-27 | they leave after 3 days without a source |

No errors in the checks of this run. More: [the run](reports/run.md) · [the sources](reports/sources.md).

## Per country

- **Cable**: [AT](reports/cables/at.md) · [AX](reports/cables/ax.md) · [BE](reports/cables/be.md) · [BG](reports/cables/bg.md) · [BR](reports/cables/br.md) · [CH](reports/cables/ch.md) · [CZ](reports/cables/cz.md) · [DE](reports/cables/de.md) · [DK](reports/cables/dk.md) · [EE](reports/cables/ee.md) · [ES](reports/cables/es.md) · [FI](reports/cables/fi.md) · [FR](reports/cables/fr.md) · [GB](reports/cables/gb.md) · [HR](reports/cables/hr.md) · [HU](reports/cables/hu.md) · [IE](reports/cables/ie.md) · [IL](reports/cables/il.md) · [LI](reports/cables/li.md) · [LT](reports/cables/lt.md) · [LU](reports/cables/lu.md) · [MC](reports/cables/mc.md) · [MD](reports/cables/md.md) · [MK](reports/cables/mk.md) · [NL](reports/cables/nl.md) · [NO](reports/cables/no.md) · [PL](reports/cables/pl.md) · [PT](reports/cables/pt.md) · [RO](reports/cables/ro.md) · [SE](reports/cables/se.md) · [SI](reports/cables/si.md) · [SK](reports/cables/sk.md) · [UA](reports/cables/ua.md) · [VN](reports/cables/vn.md) · [any country](reports/cables/xx.md) (35)
- **Terrestrial**: [AD](reports/terrestrial/ad.md) · [AL](reports/terrestrial/al.md) · [AM](reports/terrestrial/am.md) · [AT](reports/terrestrial/at.md) · [AU](reports/terrestrial/au.md) · [AX](reports/terrestrial/ax.md) · [AZ](reports/terrestrial/az.md) · [BA](reports/terrestrial/ba.md) · [BE](reports/terrestrial/be.md) · [BG](reports/terrestrial/bg.md) · [BL](reports/terrestrial/bl.md) · [BY](reports/terrestrial/by.md) · [CH](reports/terrestrial/ch.md) · [CO](reports/terrestrial/co.md) · [CY](reports/terrestrial/cy.md) · [CZ](reports/terrestrial/cz.md) · [DE](reports/terrestrial/de.md) · [DK](reports/terrestrial/dk.md) · [EE](reports/terrestrial/ee.md) · [EH](reports/terrestrial/eh.md) · [ES](reports/terrestrial/es.md) · [FI](reports/terrestrial/fi.md) · [FO](reports/terrestrial/fo.md) · [FR](reports/terrestrial/fr.md) · [GB](reports/terrestrial/gb.md) · [GE](reports/terrestrial/ge.md) · [GF](reports/terrestrial/gf.md) · [GI](reports/terrestrial/gi.md) · [GP](reports/terrestrial/gp.md) · [GR](reports/terrestrial/gr.md) · [HR](reports/terrestrial/hr.md) · [HU](reports/terrestrial/hu.md) · [ID](reports/terrestrial/id.md) · [IE](reports/terrestrial/ie.md) · [IL](reports/terrestrial/il.md) · [IR](reports/terrestrial/ir.md) · [IS](reports/terrestrial/is.md) · [IT](reports/terrestrial/it.md) · [KE](reports/terrestrial/ke.md) · [LI](reports/terrestrial/li.md) · [LS](reports/terrestrial/ls.md) · [LT](reports/terrestrial/lt.md) · [LU](reports/terrestrial/lu.md) · [LV](reports/terrestrial/lv.md) · [MA](reports/terrestrial/ma.md) · [MC](reports/terrestrial/mc.md) · [MD](reports/terrestrial/md.md) · [ME](reports/terrestrial/me.md) · [MF](reports/terrestrial/mf.md) · [MK](reports/terrestrial/mk.md) · [MQ](reports/terrestrial/mq.md) · [MT](reports/terrestrial/mt.md) · [NA](reports/terrestrial/na.md) · [NC](reports/terrestrial/nc.md) · [NL](reports/terrestrial/nl.md) · [NO](reports/terrestrial/no.md) · [NZ](reports/terrestrial/nz.md) · [PF](reports/terrestrial/pf.md) · [PL](reports/terrestrial/pl.md) · [PM](reports/terrestrial/pm.md) · [PT](reports/terrestrial/pt.md) · [RE](reports/terrestrial/re.md) · [RO](reports/terrestrial/ro.md) · [RS](reports/terrestrial/rs.md) · [RU](reports/terrestrial/ru.md) · [SE](reports/terrestrial/se.md) · [SI](reports/terrestrial/si.md) · [SK](reports/terrestrial/sk.md) · [SM](reports/terrestrial/sm.md) · [TH](reports/terrestrial/th.md) · [TN](reports/terrestrial/tn.md) · [TR](reports/terrestrial/tr.md) · [TW](reports/terrestrial/tw.md) · [UA](reports/terrestrial/ua.md) · [UG](reports/terrestrial/ug.md) · [UZ](reports/terrestrial/uz.md) · [VA](reports/terrestrial/va.md) · [VN](reports/terrestrial/vn.md) · [WF](reports/terrestrial/wf.md) · [XK](reports/terrestrial/xk.md) · [YT](reports/terrestrial/yt.md) · [ZA](reports/terrestrial/za.md) · [ZW](reports/terrestrial/zw.md) · [any country](reports/terrestrial/xx.md) (84)
- **ATSC**: [BS](reports/atsc/bs.md) · [CA](reports/atsc/ca.md) · [DO](reports/atsc/do.md) · [KR](reports/atsc/kr.md) · [MX](reports/atsc/mx.md) · [US](reports/atsc/us.md) · [any country](reports/atsc/xx.md) (7)
- **Satellite**: [13.0E](reports/satellites/13.0e.md) · [19.2E](reports/satellites/19.2e.md) · [28.2E](reports/satellites/28.2e.md) · [all 147](reports/README.md#satellite)

Per list: [satellites](reports/satellites.md) · [cable](reports/cables.md) · [terrestrial](reports/terrestrial.md) · [ATSC](reports/atsc.md)

## Licence

[GPL-2.0-or-later](LICENSE) for what this project makes. Files in [sources/](sources/) keep the terms of their source.
