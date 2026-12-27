# Terrestrial (terrestrial.xml)

Made 2026-12-27 22:24 UTC from main [c08162d3](https://github.com/kevinrossnl/dvb-tuning/commit/c08162d3e11eed556eeca48489ac97d74afa70f2), run [52180319783](https://github.com/kevinrossnl/dvb-tuning/actions/runs/52180319783).

How terrestrial.xml was made in this run: its sources, the checks and what the numbers mean.

[The list](../formats/enigma2/terrestrial.xml) · [what changed](../CHANGES.md) · [every country](README.md#terrestrial)

| What | Now |
|---|---|
| Regions | 1443 |
| Lines | 14276 |
| Last change | this run: 1 region changed |
| Lines that wait to be removed | 2 |
| Sources disagree, rows on the pages | 335 |
| Not in the list, rows on the pages | 3256 |
| Waiting, rows on the pages | 2 |
| To check, rows on the pages | 63 |

## Terrestrial (terrestrial.xml)

1443 regions in 83 countries plus 3 lists for any country, 14276 transponders (start frequencies for a scan; enigma2 finds the rest through the network information). Sources: at-rtr, au-acma, ax-artv, be-rtbf, bg-vivacom, by-beltelecom, ch-bakom, co-ane, cy-cybc, cy-dvbt2, cz-ctu, de-dvbt2hd, dk-digst, dtv-scan-tables, ee-levira, es-mtdfp, es-mtdfpregional, fi-traficom, fr-arcom, fr-jorf, gb-ofcom, ge-comcom, gi-freeview, gr-fek, hr-hakom, hu-nmhh, id-komdigi, ie-2rn, is-fjarskiptastofa, it-agcom, ls-lca, lt-rrt, lu-ilr, lv-lvrtc, ma-haca, na-cran, nl-rdi, no-ntv, nz-rsm, pl-uke, pt-meo, ro-radiocom, rs-ratel, ru-rtrs, scan-lists, se-teracom, si-rtvslo, sk-teleoff, tn-ont, tw-moda, uz-uzdtv, vn-mst, xk-ratel, za-icasa, zw-baz. One open list is enough for a line here; lines of the same region from several sources are voted like satellite transponders.

Scan lists of every channel of a country: 81 regions, 3454 transponders (AD-allchannelsscanlist, AL-allchannelsscanlist, AM-allchannelsscanlist, AT-allchannelsscanlist, AU-allchannelsscanlist, AX-allchannelsscanlist, AZ-allchannelsscanlist, BA-allchannelsscanlist, BE-allchannelsscanlist, BG-allchannelsscanlist, BL-allchannelsscanlist, BY-allchannelsscanlist, CH-allchannelsscanlist, CO-allchannelsscanlist, CY-allchannelsscanlist, CZ-allchannelsscanlist, DE-allchannelsscanlist, DK-allchannelsscanlist, EE-allchannelsscanlist, EH-allchannelsscanlist, ES-allchannelsscanlist, FI-allchannelsscanlist, FO-allchannelsscanlist, FR-allchannelsscanlist, GB-allchannelsscanlist, GE-allchannelsscanlist, GF-allchannelsscanlist, GI-allchannelsscanlist, GP-allchannelsscanlist, GR-allchannelsscanlist, HR-allchannelsscanlist, HU-allchannelsscanlist, ID-allchannelsscanlist, IE-allchannelsscanlist, IL-allchannelsscanlist, IS-allchannelsscanlist, IT-allchannelsscanlist, LI-allchannelsscanlist, LS-allchannelsscanlist, LT-allchannelsscanlist, LU-allchannelsscanlist, LV-allchannelsscanlist, MA-allchannelsscanlist, MC-allchannelsscanlist, MD-allchannelsscanlist, ME-allchannelsscanlist, MF-allchannelsscanlist, MK-allchannelsscanlist, MQ-allchannelsscanlist, MT-allchannelsscanlist, NA-allchannelsscanlist, NC-allchannelsscanlist, NL-allchannelsscanlist, NO-allchannelsscanlist, NZ-allchannelsscanlist, PF-allchannelsscanlist, PL-allchannelsscanlist, PM-allchannelsscanlist, PT-allchannelsscanlist, RE-allchannelsscanlist, RO-allchannelsscanlist, RS-allchannelsscanlist, RU-allchannelsscanlist, SE-allchannelsscanlist, SI-allchannelsscanlist, SK-allchannelsscanlist, SM-allchannelsscanlist, TH-allchannelsscanlist, TN-allchannelsscanlist, TR-allchannelsscanlist, TW-allchannelsscanlist, UA-allchannelsscanlist, UG-allchannelsscanlist, UZ-allchannelsscanlist, VA-allchannelsscanlist, VN-allchannelsscanlist, WF-allchannelsscanlist, XK-allchannelsscanlist, YT-allchannelsscanlist, ZA-allchannelsscanlist, ZW-allchannelsscanlist). A choice to scan the whole country, no confirmation that a channel is in use: not compared with the complete official lists.

Names, countries and flags: 1426 regions from curated/terrestrial/names.json; not in curated/terrestrial/names.json: 17 (they keep the name, country and flags of the sources; a maintainer adds them, docs/maintainers/): Andorra: all possible channels (AD-allchannelsscanlist), Albania: all possible channels (AL-allchannelsscanlist), Armenia: all possible channels (AM-allchannelsscanlist), Azerbaijan: all possible channels (AZ-allchannelsscanlist), Bosnia and Herzegovina: all possible channels (BA-allchannelsscanlist), Faroe Islands: all possible channels (FO-allchannelsscanlist), Liechtenstein: all possible channels (LI-allchannelsscanlist), Monaco: all possible channels (MC-allchannelsscanlist), Moldova: all possible channels (MD-allchannelsscanlist), Montenegro: all possible channels (ME-allchannelsscanlist), North Macedonia: all possible channels (MK-allchannelsscanlist), Malta: all possible channels (MT-allchannelsscanlist), San Marino: all possible channels (SM-allchannelsscanlist), Thailand: all possible channels (TH-allchannelsscanlist), Turkey: all possible channels (TR-allchannelsscanlist), Ukraine: all possible channels (UA-allchannelsscanlist), Vatican City: all possible channels (VA-allchannelsscanlist).

Lines left out because their frequency is outside the broadcasting bands (47-862 MHz; a unit error in the source): 6 (dtv-scan-tables: 6): hr-All 6.18 MHz, ke-Nairobi 1007.943 MHz, ke-Nairobi 1645.032 MHz, ke-Nairobi 5.94 MHz, ke-Nairobi 5.06 MHz, ke-Nairobi 6.74 MHz.

Lines a source lists twice in one region with the same values: 81, counted once.

<details>
<summary>Show the 84 countries</summary>

| Country | Regions | Transponders |
|---|---|---|
| Andorra (AD) | 2 | 61 |
| Albania (AL) | 1 | 57 |
| Armenia (AM) | 1 | 49 |
| Austria (AT) | 11 | 122 |
| Australia (AU) | 11 | 374 |
| Åland Islands (AX) | 2 | 59 |
| Azerbaijan (AZ) | 1 | 49 |
| Bosnia and Herzegovina (BA) | 1 | 57 |
| Belgium (BE) | 2 | 37 |
| Bulgaria (BG) | 14 | 60 |
| Saint Barthélemy (BL) | 2 | 50 |
| Belarus (BY) | 14 | 198 |
| Switzerland (CH) | 5 | 42 |
| Colombia (CO) | 35 | 547 |
| Cyprus (CY) | 4 | 44 |
| Czechia (CZ) | 30 | 318 |
| Germany (DE) | 79 | 633 |
| Denmark (DK) | 48 | 294 |
| Estonia (EE) | 36 | 163 |
| Western Sahara (EH) | 6 | 67 |
| Spain (ES) | 54 | 899 |
| Finland (FI) | 20 | 318 |
| Faroe Islands (FO) | 1 | 57 |
| France (FR) | 60 | 459 |
| United Kingdom (GB) | 99 | 736 |
| Georgia (GE) | 15 | 122 |
| French Guiana (GF) | 4 | 64 |
| Gibraltar (GI) | 2 | 58 |
| Guadeloupe (GP) | 4 | 63 |
| Greece (GR) | 33 | 284 |
| Croatia (HR) | 13 | 70 |
| Hungary (HU) | 35 | 319 |
| Indonesia (ID) | 36 | 695 |
| Ireland (IE) | 68 | 195 |
| Israel (IL) | 1 | 28 |
| Iran (IR) | 2 | 9 |
| Iceland (IS) | 8 | 117 |
| Italy (IT) | 44 | 598 |
| Kenya (KE) | 1 | 12 |
| Liechtenstein (LI) | 1 | 36 |
| Lesotho (LS) | 11 | 59 |
| Lithuania (LT) | 12 | 113 |
| Luxembourg (LU) | 2 | 37 |
| Latvia (LV) | 23 | 139 |
| Morocco (MA) | 37 | 149 |
| Monaco (MC) | 1 | 57 |
| Moldova (MD) | 1 | 49 |
| Montenegro (ME) | 1 | 57 |
| Saint Martin (MF) | 2 | 51 |
| North Macedonia (MK) | 1 | 57 |
| Martinique (MQ) | 6 | 69 |
| Malta (MT) | 1 | 36 |
| Namibia (NA) | 61 | 247 |
| New Caledonia (NC) | 4 | 79 |
| Netherlands (NL) | 14 | 146 |
| Norway (NO) | 61 | 522 |
| New Zealand (NZ) | 27 | 168 |
| French Polynesia (PF) | 9 | 103 |
| Poland (PL) | 18 | 275 |
| Saint Pierre and Miquelon (PM) | 3 | 55 |
| Portugal (PT) | 3 | 68 |
| Réunion (RE) | 4 | 68 |
| Romania (RO) | 42 | 132 |
| Serbia (RS) | 16 | 168 |
| Russia (RU) | 83 | 1097 |
| Sweden (SE) | 23 | 289 |
| Slovenia (SI) | 5 | 54 |
| Slovakia (SK) | 34 | 274 |
| San Marino (SM) | 1 | 57 |
| Thailand (TH) | 1 | 28 |
| Tunisia (TN) | 22 | 145 |
| Turkey (TR) | 1 | 57 |
| Taiwan (TW) | 2 | 17 |
| Ukraine (UA) | 8 | 80 |
| Uganda (UG) | 1 | 2 |
| Uzbekistan (UZ) | 15 | 162 |
| Vatican City (VA) | 1 | 57 |
| Vietnam (VN) | 10 | 119 |
| Wallis and Futuna (WF) | 2 | 56 |
| Kosovo (XK) | 2 | 64 |
| Mayotte (YT) | 3 | 56 |
| South Africa (ZA) | 11 | 76 |
| Zimbabwe (ZW) | 49 | 143 |
| any country | 3 | 119 |

</details>

### Terrestrial: sources disagree (134)

134 transponders, 335 values: frequency 90, constellation 43, transmission mode 43, system 42, hierarchy 41, code rate HP 38, guard interval 38. The heaviest value is used. Every value with its weight and sources: `reports/terrestrial/<country>.md`.

### Terrestrial: maintainers' corrections (6)

curated/terrestrial/corrections.json: corrections the maintainers made by hand, each with its reason and evidence ("add": a line as it should be, a vote of the source "maintainers' corrections" that outweighs all other sources; "remove": the matching lines are left out).

| Action | Region | Line | Reason | Evidence | Effect |
|---|---|---|---|---|---|
| remove | AU-ballarat | centre\_frequency 620625000 | The same channel as 620.5 MHz of the site Ballarat East, with an offset it does not have. | The licence data of ACMA (feed au-acma, read 2026-12-26): AU-ballarateast 620.5 MHz | 1 line left out |
| remove | AU-ballarat | centre\_frequency 634625000 | The same channel as 634.5 MHz of the site Ballarat East, with an offset it does not have. | The licence data of ACMA (feed au-acma, read 2026-12-26): AU-ballarateast 634.5 MHz | 1 line left out |
| remove | AU-canberra | centre\_frequency 205625000 | Channel 9A. Television left channels 9 and 9A, which are kept free for digital radio; only some remote areas still use them. ACMA has no television there on this channel. | The licence data of ACMA (feed au-acma, read 2026-12-26): AU-canberra; https://www.itu.int/en/ITU-R/GE06-Symposium-2015/Session2/201%20%20Digital%20Terrestrial%20Television%20in%20Australia%20-%20ITU%20Symposium%20-%2017%20June%202015.pdf | 1 line left out |
| remove | AU-hobart | centre\_frequency 205500000 | Channel 9A. Television left channels 9 and 9A, which are kept free for digital radio; only some remote areas still use them. ACMA has no television there on this channel. | The licence data of ACMA (feed au-acma, read 2026-12-26): AU-hobart; https://www.itu.int/en/ITU-R/GE06-Symposium-2015/Session2/201%20%20Digital%20Terrestrial%20Television%20in%20Australia%20-%20ITU%20Symposium%20-%2017%20June%202015.pdf | 1 line left out |
| remove | AU-mackay | centre\_frequency 205500000 | Channel 9A. Television left channels 9 and 9A, which are kept free for digital radio; only some remote areas still use them. ACMA has no television there on this channel. | The licence data of ACMA (feed au-acma, read 2026-12-26): AU-mackay; https://www.itu.int/en/ITU-R/GE06-Symposium-2015/Session2/201%20%20Digital%20Terrestrial%20Television%20in%20Australia%20-%20ITU%20Symposium%20-%2017%20June%202015.pdf | 1 line left out |
| remove | AU-tamworth | centre\_frequency 205625000 | Channel 9A. Television left channels 9 and 9A, which are kept free for digital radio; only some remote areas still use them. ACMA has no television there on this channel. | The licence data of ACMA (feed au-acma, read 2026-12-26): AU-tamworth; https://www.itu.int/en/ITU-R/GE06-Symposium-2015/Session2/201%20%20Digital%20Terrestrial%20Television%20in%20Australia%20-%20ITU%20Symposium%20-%2017%20June%202015.pdf | 1 line left out |

Left out: 1623 lines without enough sources (HK broadcasts in DTMB; a channel no longer in use in AX (Ålands Radio och TV); a channel no longer in use in BG (Vivacom, guide for viewers of January 2021); a channel no longer in use in CH (BAKOM, operating data of digital television of October 2026); a channel no longer in use in GR (Government Gazette (ΦΕΚ) B 1752/2020)). Every line with the reason: `reports/terrestrial/<country>.md`.

### Terrestrial: kept for now (2)

Lines of the previous terrestrial.xml that their sources no longer give; they stay until they have been missing on 3 different days in a row (REMOVE_AFTER_DAYS).

Every line with its day and the reason: `reports/terrestrial/<country>.md`.

### Terrestrial: services (0 regions)

No receiver scan with the opt-in for terrestrial reported services of a region in this run (services of receivers alone need receivers of 2 accounts).

### Terrestrial: one file per source

| File | Regions | Transponders | Source | Licence |
|---|---|---|---|---|
| [sources/terrestrial/at-rtr.xml](../sources/terrestrial/at-rtr.xml) | 59 | 160 | [RTR open data, Frequenzbuch Radio und Fernsehen (JSON, the rows Digitales Fernsehen)](https://data.rtr.at/pages/open-data/m-freqbuch), feed terrestrial/at-rtr.json of the workflow cables-terrestrial-sources | official works, free under § 7 UrhG (RTR open data terms, rtr.at/rtr/service/opendata): no legal restriction; only facts are taken; Source: KommAustria – data.rtr.at |
| [sources/terrestrial/au-acma.xml](../sources/terrestrial/au-acma.xml) | 593 | 2668 | [ACMA, broadcast transmitter data (BroadcastTransmitterExcel.xlsx, sheet DTV)](https://www.acma.gov.au/list-transmitters-licence-broadcast), feed terrestrial/au-acma.json of the maintainers | CC BY 2.5 AU (ACMA page) / CC BY 3.0 AU (data.gov.au); only facts are taken; Source: ACMA |
| [sources/terrestrial/ax-artv.xml](../sources/terrestrial/ax-artv.xml) | 1 | 2 | [Ålands Radio och TV, television frequencies (entered by hand)](https://alandsradio.ax/om-bolaget/frekvenser), feed terrestrial/ax-artv.json of the maintainers | © Ålands Radio & TV Ab; no licence stated; only facts are taken; Source: Ålands Radio och TV |
| [sources/terrestrial/be-rtbf.xml](../sources/terrestrial/be-rtbf.xml) | 1 | 1 | [RTBF, TNT: the channel of its multiplex (entered by hand)](https://www.rtbf.be/tnt), feed terrestrial/be-rtbf.json of the maintainers | © RTBF; only facts are taken; Source: RTBF |
| [sources/terrestrial/bg-vivacom.xml](../sources/terrestrial/bg-vivacom.xml) | 12 | 13 | [Vivacom, how to receive digital terrestrial TV: channel per zone (entered by hand)](https://vivacom.bg/download/terms/kak-da-priemame-cifrova-efirna-tv/1522), feed terrestrial/bg-vivacom.json of the maintainers | © Vivacom; only facts are taken; Source: Vivacom |
| [sources/terrestrial/by-beltelecom.xml](../sources/terrestrial/by-beltelecom.xml) | 94 | 284 | [Beltelecom, table of the television transmitters (entered by hand)](https://beltelecom.by/coverage-maps-table), feed terrestrial/by-beltelecom.json of the maintainers | © Beltelecom; no licence stated; only facts are taken; Source: Beltelecom |
| [sources/terrestrial/ch-bakom.xml](../sources/terrestrial/ch-bakom.xml) | 3 | 4 | [BAKOM, operating data of the transmitters of digital television (PDF)](https://www.bakom.admin.ch/de/standorte-von-sendeanlagen), feed terrestrial/ch-bakom.json of the maintainers | © Bundesamt für Kommunikation (disclaimer.admin.ch); only facts are taken; Source: Bundesamt für Kommunikation (BAKOM) |
| [sources/terrestrial/co-ane.xml](../sources/terrestrial/co-ane.xml) | 1121 | 5450 | [ANE, television plan of resolution 399 of 2026 (entered by hand)](https://normograma.mintic.gov.co/mintic/compilacion/docs/resolucion_ane_0399_2026.htm), feed terrestrial/co-ane.json of the maintainers | an official text, which may be reproduced (Law 23 of 1982, article 41); only facts are taken; Source: Agencia Nacional del Espectro (ANE), Colombia, resolution 399 of 2026 |
| [sources/terrestrial/cy-cybc.xml](../sources/terrestrial/cy-cybc.xml) | 1 | 4 | [CyBC (RIK), channels of its transmitters](https://corporate.rik.cy/sixnotites/), feed terrestrial/cy-cybc.json of the maintainers | © Cyprus Broadcasting Corporation, for personal use; only facts are taken; Source: Cyprus Broadcasting Corporation (CyBC/RIK) |
| [sources/terrestrial/cy-dvbt2.xml](../sources/terrestrial/cy-dvbt2.xml) | 2 | 4 | [Dialogos, the channels of the DVB-T2 platform (entered by hand)](https://dialogos.com.cy/tileoptikes-sychnotites-ti-allaxe-apo-simera/), feed terrestrial/cy-dvbt2.json of the maintainers | © Dialogos; only facts are taken; Source: Dialogos |
| [sources/terrestrial/cz-ctu.xml](../sources/terrestrial/cz-ctu.xml) | 280 | 471 | [ČTÚ, register of TV transmitter licences (CSV export)](https://ctu.gov.cz/vyhledavaci-databaze/prehled-televiznich-vysilacu?op=Hledat), feed terrestrial/cz-ctu.json of the maintainers | © ČTÚ; ČTÚ open data terms: share, use and cite, also commercially, with the source named; Source: ČTÚ (Český telekomunikační úřad) |
| [sources/terrestrial/de-dvbt2hd.xml](../sources/terrestrial/de-dvbt2hd.xml) | 140 | 581 | [DVB-T2 HD, DVB-T2 Standort- und Kanalübersicht (PDF)](https://www.dvb-t2hd.de/downloads), feed terrestrial/de-dvbt2hd.json of the workflow cables-terrestrial-sources | no licence stated (© DVB-T2 HD initiative, "ohne Gewähr"); only facts are taken; Source: DVB-T2 HD (dvb-t2hd.de, ARD Digital) |
| [sources/terrestrial/dk-digst.xml](../sources/terrestrial/dk-digst.xml) | 46 | 230 | [Digitaliseringsstyrelsen, annexes of the licences of the terrestrial TV network (PDF, 2020)](https://digst.dk/media/pn3norwv/bilag1_dr.pdf), feed terrestrial/dk-digst.json of the workflow cables-terrestrial-sources | no licence stated (© Digitaliseringsstyrelsen); annexes of public licences; only facts are taken; Source: Digitaliseringsstyrelsen (digst.dk) |
| [sources/terrestrial/dtv-scan-tables.xml](../sources/terrestrial/dtv-scan-tables.xml) | 1147 | 4018 | [tvheadend/dtv-scan-tables](https://github.com/tvheadend/dtv-scan-tables) (branch tvheadend), dvb-t/: one file per provider or region | GPL-2.0, the licence of that repository |
| [sources/terrestrial/ee-levira.xml](../sources/terrestrial/ee-levira.xml) | 34 | 105 | [Levira, Digilevi saatejaamad (PDF)](https://digilevi.ee/saatejaamad/), feed terrestrial/ee-levira.json of the workflow cables-terrestrial-sources | no licence stated (© AS Levira); only facts are taken; Source: Levira (AS Levira) |
| [sources/terrestrial/es-mtdfp.xml](../sources/terrestrial/es-mtdfp.xml) | 52 | 723 | [MTDFP, stations of the national DTT multiplexes (one ODS file per multiplex)](https://digital.gob.es/telecomunicaciones-infraestructuras-digitales/areas-interes/espectro-radioelectrico/servicio-radiodifusion-sonora-tv/estaciones-television-digital/estaciones-td-ambito-estatal), feed terrestrial/es-mtdfp.json of the workflow cables-terrestrial-sources | general reuse conditions of the Spanish public sector (Ley 37/2007, Real Decreto 1495/2011; digital.gob.es/nota-legal, datos.gob.es/aviso-legal): commercial and non-commercial reuse, the source cited, the meaning not changed; Source: Ministerio para la Transformación Digital y de la Función Pública |
| [sources/terrestrial/es-mtdfpregional.xml](../sources/terrestrial/es-mtdfpregional.xml) | 50 | 106 | [MTDFP, stations of the regional DTT multiplexes of the autonomous communities (one ODS file per community)](https://digital.gob.es/telecomunicaciones-infraestructuras-digitales/areas-interes/espectro-radioelectrico/servicio-radiodifusion-sonora-tv/estaciones-television-digital/estaciones-td-ambito-autonomico), feed terrestrial/es-mtdfpregional.json of the workflow cables-terrestrial-sources | general reuse conditions of the Spanish public sector (Ley 37/2007, Real Decreto 1495/2011; digital.gob.es/nota-legal, datos.gob.es/aviso-legal): commercial and non-commercial reuse, the source cited, the meaning not changed; Source: Ministerio para la Transformación Digital y de la Función Pública |
| [sources/terrestrial/fi-traficom.xml](../sources/terrestrial/fi-traficom.xml) | 233 | 527 | [Traficom open data API, TV stations (TVAsematiedot, OData JSON)](https://opendata.traficom.fi/swagger/ui/index#/TVAsematiedot), feed terrestrial/fi-traficom.json of the workflow cables-terrestrial-sources | Traficom open data: free use with attribution; Source: Traficom (Finnish Transport and Communications Agency) |
| [sources/terrestrial/fr-arcom.xml](../sources/terrestrial/fr-arcom.xml) | 59 | 397 | [Arcom, frequency plans of digital television of 2024 (entered by hand)](https://arcom.fr/sites/default/files/2024-07/00-Plan-de-Frequences-Deploiement-du-18-juillet.pdf), feed terrestrial/fr-arcom.json of the maintainers | © Arcom; no licence stated; only facts are taken; Source: Arcom (Autorité de régulation de la communication audiovisuelle et numérique) |
| [sources/terrestrial/fr-jorf.xml](../sources/terrestrial/fr-jorf.xml) | 246 | 263 | [Journal officiel (DILA), decisions of Arcom on digital television overseas](https://echanges.dila.gouv.fr/OPENDATA/JORF/), feed terrestrial/fr-jorf.json of the workflow cables-terrestrial-sources | Licence Ouverte 2.0 (Etalab); Source: Direction de l'information légale et administrative (DILA), JORF, Licence Ouverte 2.0 |
| [sources/terrestrial/gb-ofcom.xml](../sources/terrestrial/gb-ofcom.xml) | 1172 | 3831 | [Ofcom, television transmitter frequency data (XLSX, with the transmission modes of the page)](https://www.ofcom.org.uk/tv-radio-and-on-demand/coverage-and-transmitters/transmitter-frequency), feed terrestrial/gb-ofcom.json of the maintainers | Ofcom copyright, free re-use with attribution (ofcom.org.uk, copyright and information re-use); Contains Ofcom data (c) Ofcom |
| [sources/terrestrial/ge-comcom.xml](../sources/terrestrial/ge-comcom.xml) | 14 | 73 | [GNCC, annexes of the licences of MUX B, D and E (entered by hand)](https://comcom.ge/uploads/other/6/6219.pdf), feed terrestrial/ge-comcom.json of the maintainers | © Communications Commission; no licence stated; only facts are taken; Source: Georgian National Communications Commission (GNCC) |
| [sources/terrestrial/gi-freeview.xml](../sources/terrestrial/gi-freeview.xml) | 1 | 1 | [Gibraltar Freeview, announcement of 2020 in the Gibraltar Chronicle (entered by hand)](https://www.chronicle.gi/gib-freeview-announces-channel-changes/), feed terrestrial/gi-freeview.json of the maintainers | © Gibraltar Chronicle; only facts are taken; Source: Gibraltar Freeview, in the Gibraltar Chronicle of 24 September 2020 |
| [sources/terrestrial/gr-fek.xml](../sources/terrestrial/gr-fek.xml) | 31 | 220 | [Government Gazette (ΦΕΚ) B 1752/2020, frequency map of terrestrial television (entered by hand)](https://search.et.gr/el/simple-search/?selectYear=2020&selectIssue=2&documentNumber=1752), feed terrestrial/gr-fek.json of the maintainers | an official text of the state (Law 2121/1993, article 2 paragraph 5: no copyright); only facts are taken; Source: Government Gazette of Greece (ΦΕΚ) B 1752/7.5.2020 |
| [sources/terrestrial/hr-hakom.xml](../sources/terrestrial/hr-hakom.xml) | 11 | 20 | [HAKOM, channel plan of digital television per region (entered by hand)](https://hakom.hr/UserDocsImages/dokumenti/2021/Plan_digitalne_televizije-2019-raspodjela_kanala.pdf), feed terrestrial/hr-hakom.json of the maintainers | © HAKOM, © Hrvatski Telekom, © OIV; no licence stated; only facts are taken; Source: HAKOM (Hrvatska regulatorna agencija za mrežne djelatnosti), Hrvatski Telekom, OIV (Odašiljači i veze) |
| [sources/terrestrial/hu-nmhh.xml](../sources/terrestrial/hu-nmhh.xml) | 107 | 496 | [NMHH, registers of DVB-T/DVB-T2 broadcasting stations (national networks A-E, local and regional; HTML)](https://english.nmhh.hu/article/185570/Stations_in_the_national_network_of_digital_television_broadcast_DVBT_and_DVBT2), feed terrestrial/hu-nmhh.json of the workflow cables-terrestrial-sources | no licence stated (© NMHH, Nemzeti Média- és Hírközlési Hatóság); a public register; only facts are taken; Source: NMHH (Nemzeti Média- és Hírközlési Hatóság) |
| [sources/terrestrial/id-komdigi.xml](../sources/terrestrial/id-komdigi.xml) | 225 | 1278 | [Komdigi, frequency master plan of digital television (Regulation 6 of 2019)](https://peraturan.bpk.go.id/Details/255669/permenkominfo-no-6-tahun-2019), feed terrestrial/id-komdigi.json of the maintainers | no terms stated (a regulation of the ministry); only facts are taken; Source: Kementerian Komunikasi dan Informatika, Peraturan Menteri 6/2019 (Berita Negara Republik Indonesia 2019/840) |
| [sources/terrestrial/ie-2rn.xml](../sources/terrestrial/ie-2rn.xml) | 66 | 132 | [2RN, Digital Television Transmission Network (PDF, from September 2019)](https://2rn.ie/saorview-digital-tv/), feed terrestrial/ie-2rn.json of the workflow cables-terrestrial-sources | no licence stated (© 2RN, RTÉ Transmission Network DAC); only facts are taken; Source: 2RN |
| [sources/terrestrial/is-fjarskiptastofa.xml](../sources/terrestrial/is-fjarskiptastofa.xml) | 6 | 59 | [Fjarskiptastofa, UHF TV rásir DVB (XLS)](https://umsoknir.fjarskiptastofa.is/page/b1bd3134-79a9-440f-a658-1c5028ae557d), feed terrestrial/is-fjarskiptastofa.json of the workflow cables-terrestrial-sources | no licence stated (© Fjarskiptastofa); only facts are taken; Source: Fjarskiptastofa |
| [sources/terrestrial/it-agcom.xml](../sources/terrestrial/it-agcom.xml) | 42 | 534 | [AGCOM, national frequency plan of digital television (PNAF; entered by hand)](https://www.agcom.it/sites/default/files/migration/attachment/Allegato%205-5-2020.pdf), feed terrestrial/it-agcom.json of the maintainers | © AGCOM; only facts are taken; Source: AGCOM (Autorità per le garanzie nelle comunicazioni) |
| [sources/terrestrial/ls-lca.xml](../sources/terrestrial/ls-lca.xml) | 10 | 10 | [LCA, licence of Lesotho Television: the sites on air (entered by hand)](https://lca.org.ls/wp-content/uploads/2022/07/lesotho-television-final-LICENSE-DOCUMENT-2022-19-July-2022-Public.pdf), feed terrestrial/ls-lca.json of the maintainers | © LCA; no licence stated; only facts are taken; Source: Lesotho Communications Authority (LCA) |
| [sources/terrestrial/lt-rrt.xml](../sources/terrestrial/lt-rrt.xml) | 45 | 101 | [RRT, digital terrestrial television networks (HTML tables)](https://rrt.lt/veiklos-sritys/elektroniniai-rysiai/radijo-spektras/radijas-ir-televizija), feed terrestrial/lt-rrt.json of the workflow cables-terrestrial-sources | no licence stated (© Ryšių reguliavimo tarnyba); only facts are taken; Source: RRT (Ryšių reguliavimo tarnyba) |
| [sources/terrestrial/lu-ilr.xml](../sources/terrestrial/lu-ilr.xml) | 1 | 1 | [ILR, list of the television transmitters (entered by hand)](https://www.ilr.lu/publications/liste-des-emetteurs-de-programmes-de-television/), feed terrestrial/lu-ilr.json of the maintainers | © ILR; reproduction for non-commercial purposes when the source is named (ilr.lu/mentions-legales); only facts are taken; Source: Institut Luxembourgeois de Régulation (ILR) |
| [sources/terrestrial/lv-lvrtc.xml](../sources/terrestrial/lv-lvrtc.xml) | 21 | 71 | [LVRTC, digital TV broadcasting stations and frequency channels (HTML)](https://www.lvrtc.lv/en/services/tv-broadcasting/free-broadcasting/program-broadcasting-areas/), feed terrestrial/lv-lvrtc.json of the workflow cables-terrestrial-sources | no licence stated (© VAS Latvijas Valsts radio un televīzijas centrs); only facts are taken; Source: LVRTC (Latvijas Valsts radio un televīzijas centrs) |
| [sources/terrestrial/ma-haca.xml](../sources/terrestrial/ma-haca.xml) | 204 | 407 | [HACA, frequencies assigned to digital television (PDF)](https://www.haca.ma/fr/node/1434), feed terrestrial/ma-haca.json of the workflow cables-terrestrial-sources | terms of haca.ma: electronic reproduction with the source and "droits réservés" named, non-commercial use only; only facts are taken; Source: HACA (www.haca.ma), droits réservés |
| [sources/terrestrial/na-cran.xml](../sources/terrestrial/na-cran.xml) | 68 | 181 | [CRAN, frequency channelling plan for digital terrestrial television (entered by hand)](https://www.cran.na/wp-content/uploads/2025/11/8771-Gen-N808-31-Oct-2025.pdf), feed terrestrial/na-cran.json of the maintainers | © CRAN; no licence stated; a regulation in the Government Gazette; only facts are taken; Source: Communications Regulatory Authority of Namibia (CRAN), Government Gazette 8771 of 31 October 2025 |
| [sources/terrestrial/nl-rdi.xml](../sources/terrestrial/nl-rdi.xml) | 51 | 257 | [RDI, Overzicht DAB+ en DVB-T2 zenders (text file, the DVB-T2 rows)](https://www.rdi.nl/documenten/2024/08/13/overzicht-dab-en-dvb-t2-zenders), feed terrestrial/nl-rdi.json of the workflow cables-terrestrial-sources | CC0 1.0 (rdi.nl/service/copyright); only facts are taken; Source: Rijksinspectie Digitale Infrastructuur (RDI) |
| [sources/terrestrial/no-ntv.xml](../sources/terrestrial/no-ntv.xml) | 788 | 2076 | [NTV, the stations of the coverage map](https://ntv.no/sjekk-dekningskart/), feed terrestrial/no-ntv.json of the maintainers | no terms for the content found; only facts are taken; Source: Norges Televisjon (NTV) |
| [sources/terrestrial/nz-rsm.xml](../sources/terrestrial/nz-rsm.xml) | 25 | 132 | [RSM, Digital Television Channel Usage Table (PDF)](https://www.rsm.govt.nz/about/publications/digital-television-channel-usage-table), feed terrestrial/nz-rsm.json of the workflow cables-terrestrial-sources | Crown copyright; the source and its copyright status are acknowledged (rsm.govt.nz/copyright); only facts are taken; Source: Radio Spectrum Management (RSM), New Zealand, Crown copyright |
| [sources/terrestrial/pl-uke.xml](../sources/terrestrial/pl-uke.xml) | 236 | 554 | [UKE, Wykaz pozwoleń radiowych – stacje telewizyjne (CSV of the licences in force)](https://bip.uke.gov.pl/pozwolenia-radiowe/wykaz-pozwolen-radiowych-tresci/stacje-telewizyjne,5.html), feed terrestrial/pl-uke.json of the workflow cables-terrestrial-sources | UKE re-use terms (bip.uke.gov.pl, Ponowne wykorzystanie informacji): re-use allowed with the source, the date the information was made and the date it was fetched; processed (only facts are taken); Source: UKE (Urząd Komunikacji Elektronicznej), processed |
| [sources/terrestrial/pt-meo.xml](../sources/terrestrial/pt-meo.xml) | 1 | 16 | [MEO, TDT transmitters (the JSON of tdt.telecom.pt/emissores)](https://tdt.telecom.pt/emissores), feed terrestrial/pt-meo.json of the workflow cables-terrestrial-sources | no licence stated (© MEO - Serviços de Comunicações e Multimédia, S.A.); only facts are taken; Source: MEO (TDT, tdt.telecom.pt) |
| [sources/terrestrial/ro-radiocom.xml](../sources/terrestrial/ro-radiocom.xml) | 228 | 228 | [Radiocom, transmitters of the DVB-T2 multiplex MUX 1 (PDF)](https://www.radiocom.ro/despre-noi/dvb-t2-televiziune-digitala/), feed terrestrial/ro-radiocom.json of the workflow cables-terrestrial-sources | re-use not mentioned in the terms of the site (© Societatea Națională de Radiocomunicații S.A.); only facts are taken; Source: Radiocom (Societatea Națională de Radiocomunicații S.A.) |
| [sources/terrestrial/rs-ratel.xml](../sources/terrestrial/rs-ratel.xml) | 14 | 84 | [RATEL, allotment plan for 470 to 694 MHz (entered by hand)](https://www.ratel.rs/storage/upload/2024/12/Pravilnik-plan-raspodele-frekvencija-%281%29.pdf), feed terrestrial/rs-ratel.json of the maintainers | only facts are taken; Source: Official Gazette of the Republic of Serbia 103/2024 of 24 December 2024 (RATEL) |
| [sources/terrestrial/ru-rtrs.xml](../sources/terrestrial/ru-rtrs.xml) | 4982 | 9942 | [RTRS, network of digital terrestrial TV per region (HTML tables)](https://moscow.rtrs.ru/tv/efirnoe-televeshchanie/), feed terrestrial/ru-rtrs.json of the maintainers | © РТРС (ФГУП «Российская телевизионная и радиовещательная сеть»); no open licence stated; only facts are taken; Source: RTRS (Российская телевизионная и радиовещательная сеть) |
| [sources/terrestrial/scan-lists.xml](../sources/terrestrial/scan-lists.xml) | 83 | 3571 | [curated/dvb-t/scan-lists.json](https://github.com/kevinrossnl/dvb-tuning/blob/main/curated/dvb-t/scan-lists.json): every channel that is possible, by calculation | GPL-2.0-or-later, the licence of this project |
| [sources/terrestrial/se-teracom.xml](../sources/terrestrial/se-teracom.xml) | 560 | 561 | [Teracom, Frekvenstabeller tv (the county pages, HTML)](https://driftstatus.teracom.se/tv/frekvenstabeller), feed terrestrial/se-teracom.json of the workflow cables-terrestrial-sources | no licence stated (© Teracom Samhällsnät AB); only facts are taken; Source: Teracom (Teracom Samhällsnät AB) |
| [sources/terrestrial/si-rtvslo.xml](../sources/terrestrial/si-rtvslo.xml) | 3 | 10 | [RTV Slovenija, DVB-T transmitters of multiplex A (entered by hand)](https://www.rtvslo.si/oz/oddajniki/dvbt), feed terrestrial/si-rtvslo.json of the maintainers | © RTV Slovenija; only facts are taken; Source: RTV Slovenija (channels); dvbt.uporabi.net and satbroadcasts.com (areas) |
| [sources/terrestrial/sk-teleoff.xml](../sources/terrestrial/sk-teleoff.xml) | 81 | 211 | [Úrad pre reguláciu elektronických komunikácií a poštových služieb, list of DTV transmitters (XLSX)](https://www.teleoff.gov.sk/urad/odbory-oddelenia/odbor-spravy-frekvencneho-spektra/sprava-frekvencii-regulacia/televizne-rozhlasove-vysielanie/zoznam-dvb-t-vysielacov/), feed terrestrial/sk-teleoff.json of the workflow cables-terrestrial-sources | no licence stated; the regulator publishes the list for further processing ("určené na ďalšie spracovanie"); only facts are taken; Source: Úrad pre reguláciu elektronických komunikácií a poštových služieb (teleoff.gov.sk) |
| [sources/terrestrial/tn-ont.xml](../sources/terrestrial/tn-ont.xml) | 20 | 73 | [ONT, search page of the frequencies, MUX TNT](https://www.telediffusion.net.tn/rech_freq2.php), feed terrestrial/tn-ont.json of the maintainers | no terms for the content found; only facts are taken; Source: Office National de la Télédiffusion (ONT), Tunisia |
| [sources/terrestrial/tw-moda.xml](../sources/terrestrial/tw-moda.xml) | 1 | 6 | [MODA, radio frequency supply plan: the bands of terrestrial television (entered by hand)](https://www-api.moda.gov.tw/File/Get/moda/zh-tw/Mrbx00R7mtGIJje), feed terrestrial/tw-moda.json of the maintainers | a regulation of the ministry, no terms in the document; only facts are taken; Source: Ministry of Digital Affairs (MODA), Taiwan |
| [sources/terrestrial/uz-uzdtv.xml](../sources/terrestrial/uz-uzdtv.xml) | 13 | 88 | [Uzdigital TV, list of the frequencies to scan (HTML, no date)](https://uzdtv.uz/ru/instructions/spisok-chastot-dlya-skanirovanie-telekanalov), feed terrestrial/uz-uzdtv.json of the workflow cables-terrestrial-sources | © Uzdigital TV, all rights reserved; only facts are taken; Source: Uzdigital TV (uzdtv.uz) |
| [sources/terrestrial/vn-mst.xml](../sources/terrestrial/vn-mst.xml) | 5 | 72 | [MST, channel plan of digital television for 470 to 694 MHz (Circular 27/2026/TT-BKHCN)](https://congbao.chinhphu.vn/van-ban/thong-tu-so-27-2026-tt-bkhcn-469693.htm), feed terrestrial/vn-mst.json of the maintainers | free to publish again when congbao.chinhphu.vn is named; only facts are taken; Source: congbao.chinhphu.vn, Circular 27/2026/TT-BKHCN (Official Gazette of Vietnam 333) |
| [sources/terrestrial/xk-ratel.xml](../sources/terrestrial/xk-ratel.xml) | 1 | 7 | [RATEL, allotment plan for 470 to 694 MHz, the rows for Kosovo (entered by hand)](https://www.ratel.rs/storage/upload/2024/12/Pravilnik-plan-raspodele-frekvencija-%281%29.pdf), feed terrestrial/xk-ratel.json of the maintainers | only facts are taken; Source: Official Gazette of the Republic of Serbia 103/2024 of 24 December 2024 (RATEL) |
| [sources/terrestrial/za-icasa.xml](../sources/terrestrial/za-icasa.xml) | 9 | 46 | [ICASA, frequency assignment plan for 470 to 694 MHz: multiplexes 1 and 2 (entered by hand)](https://www.gov.za/sites/default/files/gcis_document/202005/43341gen284s.pdf), feed terrestrial/za-icasa.json of the maintainers | © GCIS; use for non-commercial informational or reference purposes (gov.za/terms-and-conditions-use); only facts are taken; Source: Independent Communications Authority of South Africa (ICASA), Government Gazette 43341 of 22 May 2020 |
| [sources/terrestrial/zw-baz.xml](../sources/terrestrial/zw-baz.xml) | 48 | 94 | [BAZ, frequency allotment plan of digital television (Government Gazette, PDF)](https://www.zbcnews.co.zw/), feed terrestrial/zw-baz.json of the maintainers | no terms in the document; only facts are taken; Source: Broadcasting Authority of Zimbabwe (BAZ), Zimbabwean Government Gazette of 23 May 2025, General Notices 1008 and 1009 |


### Terrestrial: age of the lists

The year in which the content of the regions last changed at the newest of their sources that has a date. It is never the day we read it. "Not known": no source says when, or it changed after the dates were last looked up. "Worked out": a list of every channel, made by this project.

| Last changed | Regions |
|---|---:|
| 2026 | 92 |
| 2024 | 25 |
| 2021 | 2 |
| 2020 | 35 |
| 2019 | 1 |
| 2018 | 15 |
| 2017 | 3 |
| 2016 | 5 |
| 2015 | 20 |
| 2014 | 19 |
| 2013 | 7 |
| 2012 | 14 |
| 2011 | 22 |
| 2010 | 4 |
| 2009 | 4 |
| 2008 | 4 |
| worked out | 82 |
| not known | 1089 |

Old regions: 9, marked on the page of their country. Every source we name for them is more than 3 years without a change. Lists of every channel do not count.

### Terrestrial: above the broadcasting band (754)

Lines above the highest broadcasting frequency of their country (curated/terrestrial/band-limits.json: per country the limit, the date it applies from and its reference) that no official feed of that country lists in the same region: left out of this run's result; a line of the previous terrestrial.xml stays until it has been missing on REMOVE_AFTER_DAYS different days in a row ("kept for now" above).

Above 694 MHz: SE 447, ES 175, HU 40, SK 30, AU 28, IS 12, PL 7, ZA 4, IE 2, LV 2, RO 2, UG 2, VN 2, KE 1.
References: AU: The Government of Australia and Free TV Australia: 694-820 MHz (channels 52 to 69) was cleared of television by 31 December 2014; the licence data of ACMA ends at 690.5 MHz; EU/EEA, GB and CH: Decision (EU) 2017/899: the 694-790 MHz band for wireless broadband by 30 June 2020 (a delay of up to two years allowed); 470-694 MHz stays for broadcasting at least until 2030; KE: Kenya at the ITU symposium of June 2015: digital television is planned in channels 21 to 48 (470-694 MHz) only; UG: UCC, national table of frequency allocations of 2024: 470-694 MHz for digital television, 694-790 MHz for mobile networks; VN: MST, Circular 27/2026/TT-BKHCN: the channel plan of television is for 470-694 MHz; ZA: ICASA, digital terrestrial television regulations of 2026: the multiplexes are in 470-694 MHz.

Every line with its sources: `reports/terrestrial/<country>.md`.

Kept because an official feed of the country lists them: 12 (Alūksne (LV-aluksne) 770 MHz (lv-lvrtc), Cesvaine (LV-cesvaine) 770 MHz (lv-lvrtc), Daugavpils (LV-daugavpils) 714 MHz (lv-lvrtc), Daugavpils (LV-daugavpils) 754 MHz (lv-lvrtc), Kuldīga (LV-kuldiga) 722 MHz (lv-lvrtc), Rēzekne (LV-rezekne) 706 MHz (lv-lvrtc), Valmiera (LV-valmiera) 706 MHz (lv-lvrtc), Valmiera (LV-valmiera) 714 MHz (lv-lvrtc), Valmiera (LV-valmiera) 738 MHz (lv-lvrtc), Ventspils (LV-ventspils) 722 MHz (lv-lvrtc), Viesīte (LV-viesite) 730 MHz (lv-lvrtc), Viesīte (LV-viesite) 786 MHz (lv-lvrtc)).

Above 694 MHz in countries without a limit in curated/terrestrial/band-limits.json (reported only): 2977 (RU 2125, UA 31, LS 22, AD 21, AL 21, AM 21, AX 21, AZ 21, BA 21, BL 21, BY 21, EH 21, FO 21, GE 21, GF 21, GI 21, GP 21, ID 21, MA 21, MC 21, MD 21, ME 21, MF 21, MK 21, MQ 21, NA 21, NC 21, PF 21, PM 21, RE 21, RS 21, SM 21, TN 21, TR 21, UZ 21, VA 21, WF 21, XK 21, any country 21, YT 21, ZW 21, CO 1).

### Terrestrial: channels no longer in use (54)

Countries that ended (nearly) all of their terrestrial television or whose channels are all known (curated/terrestrial/band-limits.json "in_use"): the lines that only the open lists give on another channel than those still in use, or than those an official feed gives for the region, left out in the same way.

- AX: 506 MHz, 530 MHz (since 2026-12-23, Ålands Radio och TV: two multiplexes, channels 25 and 28, both DVB-T2)
- BG: 514 MHz, 522 MHz, 538 MHz, 562 MHz, 578 MHz, 586 MHz, 602 MHz, 626 MHz, 634 MHz, 642 MHz, 666 MHz (since 2021-01-06, Vivacom, guide for viewers of January 2021: the channel of every single-frequency network)
- CH: 554 MHz, 578 MHz (since 2026-10-27, BAKOM, operating data of digital television of October 2026: local multiplexes on channels 31 and 34; SRG ended its network in June 2019)
- GR: 474 MHz, 482 MHz, 490 MHz, 498 MHz, 506 MHz, 514 MHz, 522 MHz, 530 MHz, 538 MHz, 546 MHz, 554 MHz, 562 MHz, 570 MHz, 578 MHz, 586 MHz, 594 MHz, 602 MHz, 610 MHz, 618 MHz, 626 MHz, 634 MHz, 642 MHz, 650 MHz, 658 MHz, 666 MHz, 674 MHz, 682 MHz, 690 MHz (since 2020-05-07, Government Gazette (ΦΕΚ) B 1752/2020: the frequency map, channels 21 to 48, each in some of the areas)
- HK: none, the television there is DTMB (since 2007-06-04, The Telecommunications Authority chose the national standard (DTMB) for Hong Kong on 4 June 2007)

Every line with its sources: `reports/terrestrial/<country>.md`.

### Terrestrial: no TV channel (33)

Lines that only the open lists give on a frequency that is no TV channel of their country (docs/how-it-works/cables-terrestrial-values.md "Channel plan"), left out in the same way.

AU 2, ES 30, SK 1. Every line with its sources: `reports/terrestrial/<country>.md`.


### Terrestrial: complete official lists (776)

A feed of an official list that covers every multiplex of its country (set per source) makes the lines that only the open lists (dtv-scan-tables) give in the regions it lists unconfirmed, when it voted in this run, was read at most 45 days ago (COMPLETE_FEED_MAX_AGE_DAYS), passes the guard against its baseline and is no list of one channel per site (unless its module declares fewer multiplexes in its country). They are left out of this run's result; a line of the previous file stays until it has been missing on REMOVE_AFTER_DAYS different days in a row ("kept for now" above). Regions the list does not know are not touched.

| Feed | Country | State | Read | Regions it lists | Lines unconfirmed |
|---|---|---|---|---|---|
| cz-ctu | CZ | not complete | 2026-12-26 | 280 | 0 |
| fi-traficom | FI | not complete | 2026-12-21 | 233 | 0 |
| de-dvbt2hd | DE | not complete | 2026-12-21 | 140 | 0 |
| se-teracom | SE | used | 2026-12-21 | 560 | 742 |
| es-mtdfp | ES | not complete | 2026-12-21 | 52 | 0 |
| sk-teleoff | SK | not complete | 2026-12-21 | 81 | 0 |
| hu-nmhh | HU | used | 2026-12-21 | 107 | 0 |
| nl-rdi | NL | used | 2026-12-21 | 51 | 0 |
| es-mtdfpregional | ES | not complete | 2026-12-21 | 50 | 0 |
| pt-meo | PT | not complete | 2026-12-21 | 1 | 0 |
| lt-rrt | LT | not complete | 2026-12-21 | 45 | 0 |
| is-fjarskiptastofa | IS | not complete | 2026-12-21 | 6 | 0 |
| gb-ofcom | GB | used | 2026-12-26 | 1172 | 3 |
| au-acma | AU | not complete | 2026-12-26 | 593 | 0 |
| at-rtr | AT | not complete | 2026-12-20 | 59 | 0 |
| pl-uke | PL | used | 2026-12-21 | 236 | 4 |
| ie-2rn | IE | used | 2026-12-21 | 66 | 0 |
| ee-levira | EE | not complete | 2026-12-21 | 34 | 0 |
| nz-rsm | NZ | used | 2026-12-21 | 25 | 27 |
| lv-lvrtc | LV | not complete | 2026-12-21 | 21 | 0 |
| ru-rtrs | RU | not complete | 2026-12-21 | 4982 | 0 |
| ax-artv | AX | not complete | 2026-12-23 | 1 | 0 |
| be-rtbf | BE | not complete | 2026-12-23 | 1 | 0 |
| bg-vivacom | BG | not complete | 2026-12-23 | 12 | 0 |
| by-beltelecom | BY | not complete | 2026-12-23 | 94 | 0 |
| ch-bakom | CH | not complete | 2026-12-26 | 3 | 0 |
| co-ane | CO | not complete | 2026-12-23 | 1121 | 0 |
| cy-cybc | CY | not complete | 2026-12-26 | 1 | 0 |
| cy-dvbt2 | CY | not complete | 2026-12-23 | 3 | 0 |
| dk-digst | DK | not complete | 2026-12-26 | 46 | 0 |
| fr-arcom | FR | not complete | 2026-12-22 | 59 | 0 |
| fr-jorf | FR | not complete | 2026-12-24 | 246 | 0 |
| ge-comcom | GE | not complete | 2026-12-23 | 15 | 0 |
| gi-freeview | GI | not complete | 2026-12-23 | 1 | 0 |
| gr-fek | GR | not complete | 2026-12-23 | 31 | 0 |
| hr-hakom | HR | not complete | 2026-12-22 | 11 | 0 |
| id-komdigi | ID | not complete | 2026-12-24 | 225 | 0 |
| it-agcom | IT | not complete | 2026-12-23 | 42 | 0 |
| ls-lca | LS | not complete | 2026-12-23 | 11 | 0 |
| lu-ilr | LU | not complete | 2026-12-23 | 1 | 0 |
| ma-haca | MA | not complete | 2026-12-27 | 204 | 0 |
| na-cran | NA | not complete | 2026-12-23 | 68 | 0 |
| no-ntv | NO | not complete | 2026-12-26 | 788 | 0 |
| ro-radiocom | RO | not complete | 2026-12-26 | 228 | 0 |
| rs-ratel | RS | not complete | 2026-12-23 | 14 | 0 |
| si-rtvslo | SI | not complete | 2026-12-22 | 3 | 0 |
| tn-ont | TN | not complete | 2026-12-24 | 20 | 0 |
| tw-moda | TW | not complete | 2026-12-23 | 1 | 0 |
| uz-uzdtv | UZ | not complete | 2026-12-26 | 13 | 0 |
| vn-mst | VN | not complete | 2026-12-24 | 6 | 0 |
| xk-ratel | XK | not complete | 2026-12-23 | 1 | 0 |
| za-icasa | ZA | not complete | 2026-12-23 | 10 | 0 |
| zw-baz | ZW | not complete | 2026-12-26 | 49 | 0 |

- SE (se-teracom): 742 lines unconfirmed in 245 regions; not known to the list (untouched): 31 regions, 64 lines.
  one multiplex per site declared (since 2026-01-12, Nordicom, Nordic terrestrial television regulation 2026, Sweden: only MUX 1 in use since 2 January 2026; TV4 left the terrestrial network on 12 January 2026 (TV4, TT): https://www.nordicom.gu.se/digi-pub/2026-2-nordic-terrestrial-television-regulation/sweden.html).
- HU (hu-nmhh): 0 lines unconfirmed in 0 regions; not known to the list (untouched): 13 regions, 18 lines.
- NL (nl-rdi): 0 lines unconfirmed in 0 regions; not known to the list (untouched): 8 regions, 40 lines.
- GB (gb-ofcom): 3 lines unconfirmed in 3 regions; not known to the list (untouched): 1 regions, 6 lines.
- PL (pl-uke): 4 lines unconfirmed in 4 regions; not known to the list (untouched): 4 regions, 24 lines.
- IE (ie-2rn): 0 lines unconfirmed in 0 regions; not known to the list (untouched): 0 regions, 0 lines.
- NZ (nz-rsm): 27 lines unconfirmed in 24 regions; not known to the list (untouched): 0 regions, 0 lines.

Every line with its sources: `reports/terrestrial/<country>.md`.


### Terrestrial: regions per country

For the countries with an official feed (curated/terrestrial/regions.json, dvbgen/regions.py): a country list with every channel in use, area lists and the main stations; the other transmitter sites are folded into their area and the country list (their lines stay in sources/terrestrial/<feed>.xml and provenance/terrestrial/).

| Country | Regions | Country list | Area lists | Main stations | Sites folded | Sites without area | Other regions folded |
|---|---|---|---|---|---|---|---|
| Austria (AT) | 11 | 1 | 9 | 0 | 59 | 0 | 0 |
| Australia (AU) | 11 | 1 | 9 | 0 | 593 | 0 | 17 |
| Åland Islands (AX) | 2 | 1 | 0 | 0 | 1 | 0 | 0 |
| Belgium (BE) | 2 | 1 | 0 | 0 | 1 | 0 | 0 |
| Bulgaria (BG) | 14 | 1 | 0 | 0 | 0 | 0 | 0 |
| Saint Barthélemy (BL) | 2 | 1 | 0 | 0 | 3 | 0 | 0 |
| Belarus (BY) | 14 | 1 | 6 | 6 | 88 | 0 | 0 |
| Switzerland (CH) | 5 | 1 | 0 | 0 | 0 | 0 | 2 |
| Colombia (CO) | 35 | 1 | 33 | 0 | 1121 | 0 | 0 |
| Cyprus (CY) | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| Czechia (CZ) | 30 | 1 | 14 | 14 | 266 | 0 | 0 |
| Germany (DE) | 79 | 1 | 16 | 61 | 79 | 0 | 0 |
| Denmark (DK) | 48 | 1 | 0 | 0 | 0 | 0 | 0 |
| Estonia (EE) | 36 | 1 | 0 | 0 | 0 | 0 | 0 |
| Western Sahara (EH) | 6 | 1 | 0 | 4 | 1 | 0 | 0 |
| Spain (ES) | 54 | 1 | 0 | 0 | 0 | 0 | 15 |
| Finland (FI) | 20 | 1 | 18 | 0 | 233 | 0 | 82 |
| France (FR) | 60 | 1 | 0 | 58 | 1 | 0 | 0 |
| United Kingdom (GB) | 99 | 1 | 3 | 94 | 1078 | 0 | 1 |
| Georgia (GE) | 15 | 0 | 0 | 0 | 0 | 0 | 0 |
| French Guiana (GF) | 4 | 1 | 0 | 2 | 17 | 0 | 0 |
| Gibraltar (GI) | 2 | 1 | 0 | 0 | 1 | 0 | 0 |
| Guadeloupe (GP) | 4 | 1 | 0 | 2 | 10 | 0 | 0 |
| Greece (GR) | 33 | 1 | 0 | 0 | 0 | 0 | 0 |
| Croatia (HR) | 13 | 1 | 0 | 0 | 0 | 0 | 0 |
| Hungary (HU) | 35 | 1 | 20 | 13 | 94 | 0 | 13 |
| Indonesia (ID) | 36 | 1 | 34 | 0 | 225 | 0 | 0 |
| Ireland (IE) | 68 | 1 | 0 | 0 | 0 | 0 | 0 |
| Iceland (IS) | 8 | 1 | 0 | 0 | 0 | 0 | 1 |
| Italy (IT) | 44 | 1 | 0 | 0 | 0 | 0 | 0 |
| Lesotho (LS) | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| Lithuania (LT) | 12 | 1 | 10 | 0 | 45 | 3 | 0 |
| Luxembourg (LU) | 2 | 1 | 0 | 0 | 1 | 0 | 0 |
| Latvia (LV) | 23 | 1 | 0 | 0 | 0 | 0 | 0 |
| Morocco (MA) | 37 | 1 | 0 | 35 | 164 | 0 | 0 |
| Saint Martin (MF) | 2 | 1 | 0 | 0 | 2 | 0 | 0 |
| Martinique (MQ) | 6 | 1 | 0 | 4 | 16 | 0 | 0 |
| Namibia (NA) | 61 | 1 | 0 | 59 | 9 | 0 | 0 |
| New Caledonia (NC) | 4 | 1 | 0 | 2 | 68 | 0 | 0 |
| Netherlands (NL) | 14 | 1 | 12 | 0 | 51 | 0 | 8 |
| Norway (NO) | 61 | 1 | 15 | 44 | 744 | 0 | 1 |
| New Zealand (NZ) | 27 | 1 | 0 | 0 | 0 | 0 | 0 |
| French Polynesia (PF) | 9 | 1 | 5 | 2 | 59 | 0 | 0 |
| Poland (PL) | 18 | 1 | 16 | 0 | 236 | 0 | 4 |
| Saint Pierre and Miquelon (PM) | 3 | 1 | 0 | 1 | 2 | 0 | 0 |
| Portugal (PT) | 3 | 1 | 0 | 0 | 0 | 0 | 0 |
| Réunion (RE) | 4 | 1 | 0 | 2 | 33 | 0 | 0 |
| Romania (RO) | 42 | 1 | 40 | 0 | 228 | 0 | 2 |
| Serbia (RS) | 16 | 1 | 0 | 0 | 0 | 0 | 0 |
| Russia (RU) | 83 | 1 | 81 | 0 | 4982 | 0 | 8 |
| Sweden (SE) | 23 | 1 | 21 | 0 | 560 | 0 | 31 |
| Slovenia (SI) | 5 | 1 | 0 | 0 | 0 | 0 | 1 |
| Slovakia (SK) | 34 | 1 | 8 | 24 | 57 | 0 | 5 |
| Tunisia (TN) | 22 | 1 | 0 | 0 | 0 | 0 | 0 |
| Taiwan (TW) | 2 | 1 | 0 | 0 | 1 | 0 | 0 |
| Uzbekistan (UZ) | 15 | 1 | 0 | 0 | 0 | 0 | 0 |
| Vietnam (VN) | 10 | 0 | 0 | 0 | 0 | 0 | 0 |
| Wallis and Futuna (WF) | 2 | 1 | 0 | 0 | 9 | 0 | 0 |
| Kosovo (XK) | 2 | 1 | 0 | 0 | 1 | 0 | 0 |
| Mayotte (YT) | 3 | 1 | 0 | 1 | 11 | 0 | 0 |
| South Africa (ZA) | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| Zimbabwe (ZW) | 49 | 0 | 0 | 0 | 0 | 0 | 0 |

- Warning: Germany (DE): 79 regions, more than 60.
- Warning: United Kingdom (GB): 99 regions, more than 60.
- Warning: Ireland (IE): 68 regions, more than 60.
- Warning: Namibia (NA): 61 regions, more than 60.
- Warning: Norway (NO): 61 regions, more than 60.
- Warning: Russia (RU): 83 regions, more than 60.

<details>
<summary>Lithuania (LT): 3 folded sites without an area (only in the country list until the feed gives their area or a maintainer adds it to "areas" of curated/terrestrial/regions.json)</summary>

Juzinos k., Karužiškių vs., Venta

</details>

<details>
<summary>191 regions no official feed has, folded into the country list of their country (the regions follow the source)</summary>

Canberra Black Mt (AU-canberrablackmt), CoffsHarbour BruxnerPark (AU-coffsharbourbruxnerpark), CoffsHarbour MtMoombil (AU-coffsharbourmtmoombil), Coonabarabran (AU-coonabarabran), Devonport (AU-devonport), FraserCoast Bundaberg (AU-frasercoastbundaberg), Gippsland (AU-gippsland), Goulburn Rocky Hill (AU-goulburnrockyhill), Hervey Bay Ghost Hill (AU-herveybayghosthill), Melbourne Selby (AU-melbourneselby), Melbourne Upwey (AU-melbourneupwey), SpencerGulf (AU-spencergulf), SunshineCoast (AU-sunshinecoast), Sutherland (AU-sutherland), Sydney Kings Cross (AU-sydneykingscross), Taree PortMac MiddleBrother (AU-tareeportmacmiddlebrother), unknown (AU-unknown), Citycable (CH-citycable), Geneva (CH-geneva), Alava (ES-alava), Alfabia (ES-alfabia), Alicante (ES-alicante), Carceres (ES-carceres), Collserola (ES-collserola), Donostia (ES-donostia), Murcia Carrascoy (ES-murciacarrascoy), Muros Noia (ES-murosnoia), Pamplona (ES-pamplona), Santiago de Compostela (ES-santiagodecompostela), SC Tenerife (ES-sctenerife), TELECABLE Asturias (ES-telecableasturias), Tenerife (ES-tenerife), Valencia (ES-valencia), Vilamarxant (ES-vilamarxant), Anjalankoski Ruotila (FI-anjalankoskiruotila), Enontekio Ahovaara (FI-enontekioahovaara), Fiskars (FI-fiskars), Hameenlinna Painokangas (FI-hameenlinnapainokangas), Honkajoki Teollisuustie (FI-honkajokiteollisuustie), Inari Saarineitamovaara (FI-inarisaarineitamovaara), Jalasjarvi (FI-jalasjarvi), Jamsankoski (FI-jamsankoski), Joensuu Vestinkallio (FI-joensuuvestinkallio), Joroinen Puukkola (FI-joroinenpuukkola), Joutsa Lankia (FI-joutsalankia), Joutseno (FI-joutseno), Kaavi Sivakkavaara (FI-kaavisivakkavaara), Kajaani Pollyvaara (FI-kajaanipollyvaara), Kangaslampi (FI-kangaslampi), Kangasniemi Turkinmaki (FI-kangasniemiturkinmaki), Kankaanpaa Tapala (FI-kankaanpaatapala), Karigasniemi (FI-karigasniemi), Kaunispaa (FI-kaunispaa), Kerimaki (FI-kerimaki), Keuruu Hantamaki (FI-keuruuhantamaki), Kiihtelysvaara (FI-kiihtelysvaara), Kilpisjarvi (FI-kilpisjarvi), Koli (FI-koli), Korpilahti Vaarunvuori (FI-korpilahtivaarunvuori), Korppoo (FI-korppoo), Kuhmo Niva (FI-kuhmoniva), Kurikka Santavuori (FI-kurikkasantavuori), Kustavi Viherlahti (FI-kustaviviherlahti), Kuusamo Hamppulampi (FI-kuusamohamppulampi), Kyyjarvi Noposenaho (FI-kyyjarvinoposenaho), Lahti (FI-lahti), Lavia (FI-lavia), Luopioinen (FI-luopioinen), Mantta (FI-mantta), Muonio Olostunturi (FI-muonioolostunturi), Nilsia (FI-nilsia), Nilsia Keski Siikajarvi (FI-nilsiakeskisiikajarvi), Nilsia Pisa (FI-nilsiapisa), Nokia Siuro (FI-nokiasiuro), Nummi Pusula Hoynola (FI-nummipusulahoynola), Nuorgam Njallavaara (FI-nuorgamnjallavaara), Nuorgam Raja (FI-nuorgamraja), Nurmes Kortevaara (FI-nurmeskortevaara), Parkano Sopukallio (FI-parkanosopukallio), Pello Ratasvaara (FI-pelloratasvaara), Pernaja (FI-pernaja), Porvoo Suomenkyla (FI-porvoosuomenkyla), Pudasjarvi Kangasvaara (FI-pudasjarvikangasvaara), Pyhatunturi (FI-pyhatunturi), Pyhavuori (FI-pyhavuori), Pylkonmaki Karankajarvi (FI-pylkonmakikarankajarvi), Ranua Haasiomaa (FI-ranuahaasiomaa), Rovaniemi Karhuvaara (FI-rovaniemikarhuvaara), Rovaniemi Rantalaki (FI-rovaniemirantalaki), Rovaniemi Sorvijarvi (FI-rovaniemisorvijarvi), Ruka (FI-ruka), Ruovesi Storminiemi (FI-ruovesistorminiemi), Salla Sallatunturi (FI-sallasallatunturi), Salo Isokyla (FI-saloisokyla), Simo Viantie (FI-simoviantie), Sipoo Norrkulla (FI-sipoonorrkulla), Soini Keisala (FI-soinikeisala), Sulkava Vaatalanmaki (FI-sulkavavaatalanmaki), Taivalkoski Taivalvaara (FI-taivalkoskitaivalvaara), Tammisaari (FI-tammisaari), Turku (FI-turku), Utsjoki Outakoski (FI-utsjokioutakoski), Utsjoki Polvarniemi (FI-utsjokipolvarniemi), Utsjoki Rovisuvanto (FI-utsjokirovisuvanto), Utsjoki Tenola (FI-utsjokitenola), Uusikaupunki Orivo (FI-uusikaupunkiorivo), Vaasa (FI-vaasa), Valtimo (FI-valtimo), Vammala Jyranvuori (FI-vammalajyranvuori), Vammala Roismala (FI-vammalaroismala), Vammala Savi (FI-vammalasavi), Varpaisjarvi Honkamaki (FI-varpaisjarvihonkamaki), Virrat Lappavuori (FI-virratlappavuori), Vuokatti (FI-vuokatti), Yllas (FI-yllas), Yllasjarvi (FI-yllasjarvi), Rosneath (GB-rosneath), Budapest (HU-budapest), Csavoly Kiskoros (HU-csavolykiskoros), Debrecen Komadi (HU-debrecenkomadi), Gerecse Dorog Tatabanya (HU-gerecsedorogtatabanya), Karancs Nagy Hideg hegy Balassagyarmat Godollo Salgotarjan Vac (HU-karancsnagyhideghegybalassagyarmatgodoll), Kekes Cegled Eger Miskolctapolca Ozd (HU-kekescegledegermiskolctapolcaozd), Miskolc Aggtelek Fony (HU-miskolcaggtelekfony), Mor Siofok Veszprem Zirc (HU-morsiofokveszpremzirc), Nagykanizsa Barcs Keszthely (HU-nagykanizsabarcskeszthely), Nyiregyhaza Tokaj Kazincbarcika Saly Satoraljaujhely (HU-nyiregyhazatokajkazincbarcikasalysatoral), Sopron Koszeg (HU-sopronkoszeg), Szombathely Vasvar Lenti Zalaegerszeg (HU-szombathelyvasvarlentizalaegerszeg), Uzd Bonyhad Dunaujvaros Szekszard Szigetvar (HU-uzdbonyhaddunaujvarosszekszardszigetvar), Reykjavik (IS-reykjavik), AlphenAanDeRijn (NL-alphenaanderijn), IJsselstein (NL-ijsselstein), KrimpenAanDeIJssel (NL-krimpenaandeijssel), Leusden (NL-leusden), Oss Br (NL-ossbr), Oss Gld (NL-ossgld), Veenendaal Gld (NL-veenendaalgld), Veenendaal Utr (NL-veenendaalutr), Trondelag Stjordal (NO-trondelagstjordal), Bydgoszcz Trzeciewiec (PL-bydgoszcztrzeciewiec), Krosno Sucha Gora (PL-krosnosuchagora), Rzeszow Baranowka (PL-rzeszowbaranowka), Solina Gora Jawor (PL-solinagorajawor), Bucharest (RO-bucharest), Deva (RO-deva), Krasnodar (RU-krasnodar), Kungur (RU-kungur), Novosibirsk (RU-novosibirsk), Perm (RU-perm), Samara (RU-samara), Vladivostok (RU-vladivostok), Volgodonsk (RU-volgodonsk), Vologda (RU-vologda), Angersjo (SE-angersjo), Borgholm Ramsattra (SE-borgholmramsattra), Byxelkrok (SE-byxelkrok), Fagersta (SE-fagersta), Farjestaden Algutsrum (SE-farjestadenalgutsrum), Faro Ajkerstrask (SE-faroajkerstrask), Flyn (SE-flyn), Frankrikegarden Frankrike (SE-frankrikegardenfrankrike), Fredros (SE-fredros), Funasdalen Funasdalsberge (SE-funasdalenfunasdalsberge), Garpenberg Kuppgarden (SE-garpenbergkuppgarden), Gnesta (SE-gnesta), Hallan (SE-hallan), Havdhem (SE-havdhem), Hemson (SE-hemson), Irevik (SE-irevik), Ivarsbyn (SE-ivarsbyn), Jamjo (SE-jamjo), Laggarberg (SE-laggarberg), Langshyttan Engelsfors (SE-langshyttanengelsfors), Ljugarn (SE-ljugarn), Molnbo Tallstugan (SE-molnbotallstugan), Norra Rorum (SE-norrarorum), Norrtalje Sodra (SE-norrtaljesodra), Pilgrimstad (SE-pilgrimstad), Siljansnas Uvberget (SE-siljansnasuvberget), Svartnas (SE-svartnas), Tannas Vastra (SE-tannasvastra), Trosa (SE-trosa), Tyringe (SE-tyringe), Vaddo Elmsta (SE-vaddoelmsta), Ljubljana (SI-ljubljana), Dunajska Streda (SK-dunajskastreda), Galanta (SK-galanta), Pezinok (SK-pezinok), Piestany (SK-piestany), Vrbove (SK-vrbove)

</details>

- 2 lines of these regions only the open lists give are not in the complete official list of their country and leave through the retention: SE 2. Every line: `reports/terrestrial/<country>.md`.

- 785 folded sites are still in curated/terrestrial/names.json (kept, not used while they are folded), for example Adelaide (AU-adelaide), Adelaide Foothills (AU-adelaidefoothills), Ballarat (AU-ballarat), Bendigo (AU-bendigo), Brisbane (AU-brisbane) and 780 more.


### Terrestrial: DVB-T or DVB-T2 in the lists of a country

In the lists of a whole country a line has DVB-T or DVB-T2 only when an official source or a receiver says so; a system that only the open lists give is "DVB-T or T2" there, so a scan tries both (dvbgen/list_systems.py). Regions keep the values of their sources, except in a country that is changing to DVB-T2 (GR). A PLP other than 0 keeps its DVB-T2 line next to it.

| Country | Lines without a proven system | "DVB-T or T2" lines for them | DVB-T2 lines that stay for their PLP |
|---|---|---|---|
| Australia (AU) | 7 | 7 | 0 |
| Spain (ES) | 1 | 1 | 0 |
| Greece (GR) | 9 | 9 | 0 |
| Ireland (IE) | 1 | 1 | 0 |
| Iceland (IS) | 3 | 3 | 0 |
| Latvia (LV) | 3 | 3 | 0 |
| New Zealand (NZ) | 11 | 11 | 0 |
| Romania (RO) | 2 | 2 | 0 |
| Slovenia (SI) | 3 | 3 | 0 |
| Uganda (UG) | 2 | 2 | 0 |


- Region IDs: 174 regions have an ID that curated/terrestrial/region-ids.json does not record yet (dvbgen/region_ids.py; record them with scripts/results/region_ids.py): AX-allchannelsscanlist, AL-allchannelsscanlist, AD-allchannelsscanlist, AM-allchannelsscanlist, AZ-allchannelsscanlist, BG-allchannelsscanlist, BA-allchannelsscanlist, BL-allchannelsscanlist, BY-allchannelsscanlist, DK-allchannelsinuse ….

## Terrestrial: not in the list of operators (39)

curated/terrestrial/operators.json knows 44 of the 83 countries of this list; 0 were looked up and have no entry for a reason. Information only: a maintainer looks for the official page of the others (docs/sources/operators.md).

<details>
<summary>Show the 39 countries</summary>

| Country | Name |
|---|---|
| `AD` | Andorra, 2 regions |
| `AL` | Albania, 1 region |
| `AM` | Armenia, 1 region |
| `AZ` | Azerbaijan, 1 region |
| `BA` | Bosnia and Herzegovina, 1 region |
| `BL` | Saint Barthélemy, 2 regions |
| `EH` | Western Sahara, 6 regions |
| `FO` | Faroe Islands, 1 region |
| `GF` | French Guiana, 4 regions |
| `GP` | Guadeloupe, 4 regions |
| `HU` | Hungary, 35 regions |
| `IL` | Israel, 1 region |
| `IR` | Iran, 2 regions |
| `IS` | Iceland, 8 regions |
| `KE` | Kenya, 1 region |
| `LI` | Liechtenstein, 1 region |
| `LT` | Lithuania, 12 regions |
| `MC` | Monaco, 1 region |
| `MD` | Moldova, 1 region |
| `ME` | Montenegro, 1 region |
| `MF` | Saint Martin, 2 regions |
| `MK` | North Macedonia, 1 region |
| `MQ` | Martinique, 6 regions |
| `MT` | Malta, 1 region |
| `NC` | New Caledonia, 4 regions |
| `PF` | French Polynesia, 9 regions |
| `PM` | Saint Pierre and Miquelon, 3 regions |
| `PT` | Portugal, 3 regions |
| `RE` | Réunion, 4 regions |
| `SK` | Slovakia, 34 regions |
| `SM` | San Marino, 1 region |
| `TH` | Thailand, 1 region |
| `TN` | Tunisia, 22 regions |
| `TR` | Turkey, 1 region |
| `UA` | Ukraine, 8 regions |
| `UG` | Uganda, 1 region |
| `VA` | Vatican City, 1 region |
| `WF` | Wallis and Futuna, 2 regions |
| `YT` | Mayotte, 3 regions |

</details>

## Official terrestrial frequencies

terrestrial.xml compared with the transmitter lists of the regulators (channels in the European raster; information only: this never changes the output). "Not in the official list": channels in a region of that country that no transmitter of the country uses (possibly outdated, for example after the 700 MHz clearance). "Not in terrestrial.xml": channels in use that no region of the country lists (a scan from these start frequencies can still find them through the network information).

- 0 new differences with the official terrestrial lists since the previous run (the countries checked in this run).
- Terrestrial feeds of official sources in this run: 53 of 54 read (the state of each in terrestrial-official.json, "feeds"; their lines in the section "Terrestrial feeds of official sources").

### GB: Ofcom

- Source: [Ofcom](https://www.ofcom.org.uk/tv-radio-and-on-demand/coverage-and-transmitters/transmitter-frequency), read by the maintainers 2026-12-26; Contains Ofcom data (c) Ofcom.
- Official: 1174 sites, 27 channels in use; terrestrial.xml: 99 regions with 36 channels.
- Not in the official list: 5, 6, 7, 8, 9, 10, 11, 12, 38.
- Not in terrestrial.xml: none.
- Regions with the name of an official site: 94, 2 with other channels.

Every region with other channels: `reports/terrestrial/gb.md`.

### CZ: ČTÚ

- Source: [ČTÚ](https://ctu.gov.cz/vyhledavaci-databaze/prehled-televiznich-vysilacu?op=Hledat), read by the maintainers 2026-12-26; Source: ČTÚ (Český telekomunikační úřad).
- Official: 280 sites, 27 channels in use; terrestrial.xml: 30 regions with 36 channels.
- Not in the official list: 5, 6, 7, 8, 9, 10, 11, 12, 48.
- Not in terrestrial.xml: none.
- Regions with the name of an official site: 14, 0 with other channels.

### FI: Traficom

- Source: [Traficom](https://opendata.traficom.fi/swagger/ui/index#/TVAsematiedot), from the feed terrestrial/fi-traficom.json 2026-12-21; Source: Traficom (Finnish Transport and Communications Agency).
- Official: 229 sites, 27 channels in use; terrestrial.xml: 20 regions with 36 channels.
- Not in the official list: 5, 6, 7, 8, 9, 10, 11, 12, 21.
- Not in terrestrial.xml: none.

### ES: MTDFP

- Source: [MTDFP](https://digital.gob.es/telecomunicaciones-infraestructuras-digitales/areas-interes/espectro-radioelectrico/servicio-radiodifusion-sonora-tv/estaciones-television-digital/estaciones-td-ambito-estatal), from the feed terrestrial/es-mtdfp.json 2026-12-21; Source: Ministerio para la Transformación Digital y de la Función Pública.
- Official: 52 sites, 28 channels in use; terrestrial.xml: 54 regions with 36 channels.
- Not in the official list: 5, 6, 7, 8, 9, 10, 11, 12.
- Not in terrestrial.xml: none.
- Regions with the name of an official site: 52, 50 with other channels.

Every region with other channels: `reports/terrestrial/es.md`.

## Output check: terrestrial.xml (0)

Errors stop the publication: a line outside 47-862 MHz (VHF band I to UHF band V).

None.

## Plausibility: terrestrial.xml (7)

Values of a line that can not exist together by the standards (dvbgen/plausibility.py). Impossible values are errors that stop the publication; the other checks are warnings only. Every line: "Check these lines" on the page of its country in reports/terrestrial/.

| Check | Lines |
|---|---|
| off the 8 MHz channel raster of UHF (European plan) | 7 |
