# Cable (cables.xml)

Made 2026-12-27 22:24 UTC from main [c08162d3](https://github.com/kevinrossnl/dvb-tuning/commit/c08162d3e11eed556eeca48489ac97d74afa70f2), run [52180319783](https://github.com/kevinrossnl/dvb-tuning/actions/runs/52180319783).

How cables.xml was made in this run: its sources, the checks and what the numbers mean.

[The list](../formats/enigma2/cables.xml) · [what changed](../CHANGES.md) · [every country](README.md#cable)

| What | Now |
|---|---|
| Providers | 174 |
| Lines | 10999 |
| Last change | 2026-12-27: first version |
| Lines that wait to be removed | 0 |
| Sources disagree, rows on the pages | 5 |
| Not in the list, rows on the pages | 1 |
| To check, rows on the pages | 683 |

## Cable (cables.xml)

174 providers in 34 countries plus 7 lists for any country, 10999 transponders (start frequencies for a scan; enigma2 finds the rest through the network information). Sources: at-kabelplus, at-kufnet, at-magenta, at-rkm, at-salzburgag, ax-alcom, be-telenet, be-telenetcompact, be-voo, bg-vivacomcable, ch-breitband, ch-leucom, ch-quickline, de-barmstedt, de-dachau, de-dittersdorf, de-engen, de-komro, de-mdcc, de-netcologne, de-oschatz, de-pyur, de-rftkabel, de-rkom, de-wilhelmtel, dk-aura, dk-glenten, dk-jordrup, dtv-scan-tables, ee-elisa, fi-elisa, fi-kaisanet, fi-lounea, fi-mpy, fi-telia, hu-one, hu-tarr, li-dorfnetz, lt-balticum, lt-balticumregion, mc-monacotelecom, md-idc, mk-telekabel, nl-ziggo, pl-toya, pl-zwmedia, ro-digi, scan-lists, se-koping, si-telemach, ua-maxnet. One open list is enough for a line here; lines of the same provider from several sources are voted like satellite transponders.

Scan lists of every channel of a country: 15 providers, 3895 transponders (AT-allchannelsscanlist, BE-allchannelsscanlist, BR-allchannelsscanlist, CH-allchannelsscanlist, DE-allchannelsscanlist, ES-allchannelsscanlist, FI-allchannelsscanlist, FR-allchannelsscanlist, GB-allchannelsscanlist, IE-allchannelsscanlist, IL-allchannelsscanlist, NL-allchannelsscanlist, PL-allchannelsscanlist, PT-allchannelsscanlist, RO-allchannelsscanlist). A choice to scan the whole country, no confirmation that a channel is in use: not compared with the complete official lists.

Names, countries and flags: 107 providers from curated/cables/names.json; not in curated/cables/names.json: 67 (they keep the name, country and flags of the sources; a maintainer adds them, docs/maintainers/): Austria: all possible channels (AT-allchannelsscanlist), KufNet (start frequency) (AT-kufnet), Magenta Graz (AT-magentagraz), Magenta Klagenfurt, Friesach (AT-magentaklagenfurtfriesach), Magenta Lienz (AT-magentalienz), Magenta Oberösterreich Ennstal (AT-magentaoberosterreichennstal), Magenta Oberösterreich West (AT-magentaoberosterreichwest), Magenta Tirol (AT-magentatirol), Magenta Vorarlberg (AT-magentavorarlberg), Magenta Wien (AT-magentawien), Magenta Wr. Neustadt/Baden (AT-magentawrneustadtbaden), RKM Mölltal (AT-rkmmolltal), Alcom (AX-alcom), Belgium: all possible channels (BE-allchannelsscanlist), Vivacom (start frequency) (BG-vivacom), Brazil: all possible channels (BR-allchannelsscanlist), Switzerland: all possible channels (CH-allchannelsscanlist), breitband.ch (start frequency) (CH-breitband), Leucom, Eschlikon (start frequency) (CH-leucomeschlikon), Leucom, Stafag (start frequency) (CH-leucomstafag), Germany: all possible channels (DE-allchannelsscanlist), Antennengemeinschaft Dittersdorf (DE-antennengemeinschaftdittersdorf), Dachau CityCom (DE-dachaucitycom), MDCC Magdeburg (DE-mdccmagdeburg), MDCC Magdeburg (old channel raster) (DE-mdccmagdeburgoldchannelraster), Oschatzer Wohnstätten (DE-oschatzerwohnstatten), R-KOM Deggendorf (DE-rkomdeggendorf), R-KOM Regensburg (DE-rkomregensburg), R-KOM Straubing (DE-rkomstraubing), Stadtwerke Barmstedt (DE-stadtwerkebarmstedt), Stadtwerke Engen (DE-stadtwerkeengen), wilhelm.tel (DE-wilhelmtel), AURA (start frequency) (DK-aura), Glenten (start frequency) (DK-glenten), Jordrup Antenneforening (start frequency) (DK-jordrupantenneforening), Spain: all possible channels (ES-allchannelsscanlist), Finland: all possible channels (FI-allchannelsscanlist), Lounea Forssa (FI-louneaforssa), Lounea Harjavalta (FI-louneaharjavalta), Lounea Huittinen (FI-louneahuittinen), Lounea Kaarinan keskusta (FI-louneakaarinankeskusta), Lounea Lohja (FI-lounealohja), Lounea Nokia (FI-louneanokia), Lounea Oulainen (FI-louneaoulainen), Lounea Turenki (FI-louneaturenki), MPY (FI-mpy), France: all possible channels (FR-allchannelsscanlist), United Kingdom: all possible channels (GB-allchannelsscanlist), One (start frequency) (HU-one), Tarr (start frequency) (HU-tarr) and 17 more.

Lines a source lists twice in one provider with the same values: 2, counted once.

<details>
<summary>Show the 35 countries</summary>

| Country | Providers | Transponders |
|---|---|---|
| Austria (AT) | 21 | 396 |
| Åland Islands (AX) | 1 | 32 |
| Belgium (BE) | 5 | 803 |
| Bulgaria (BG) | 1 | 1 |
| Brazil (BR) | 2 | 115 |
| Switzerland (CH) | 14 | 394 |
| Czechia (CZ) | 2 | 44 |
| Germany (DE) | 33 | 1206 |
| Denmark (DK) | 8 | 49 |
| Estonia (EE) | 2 | 49 |
| Spain (ES) | 2 | 202 |
| Finland (FI) | 22 | 970 |
| France (FR) | 2 | 511 |
| United Kingdom (GB) | 1 | 187 |
| Croatia (HR) | 1 | 39 |
| Hungary (HU) | 3 | 22 |
| Ireland (IE) | 1 | 396 |
| Israel (IL) | 1 | 94 |
| Liechtenstein (LI) | 1 | 31 |
| Lithuania (LT) | 2 | 2 |
| Luxembourg (LU) | 1 | 16 |
| Monaco (MC) | 1 | 1 |
| Moldova (MD) | 1 | 23 |
| North Macedonia (MK) | 17 | 370 |
| Netherlands (NL) | 4 | 1121 |
| Norway (NO) | 2 | 33 |
| Poland (PL) | 3 | 409 |
| Portugal (PT) | 2 | 213 |
| Romania (RO) | 4 | 264 |
| Sweden (SE) | 3 | 46 |
| Slovenia (SI) | 1 | 1 |
| Slovakia (SK) | 1 | 29 |
| Ukraine (UA) | 1 | 6 |
| Vietnam (VN) | 1 | 15 |
| any country | 7 | 2909 |

</details>

### Cable: sources disagree (5)

5 transponders, 5 values: modulation 5. The heaviest value is used. Every value with its weight and sources: `reports/cables/<country>.md`.

### Cable: maintainers' corrections (46)

curated/cables/corrections.json: corrections the maintainers made by hand, each with its reason and evidence ("add": a line as it should be, a vote of the source "maintainers' corrections" that outweighs all other sources; "remove": the matching lines are left out).

| Action | Provider | Line | Reason | Evidence | Effect |
|---|---|---|---|---|---|
| remove | NL-kabeltex | frequency 272000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 280000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 288000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 296000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 304000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 312000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 320000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 328000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 336000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 344000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 352000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 360000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 368000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 376000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 384000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 392000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 400000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 408000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 416000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 424000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 440000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 448000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 456000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 464000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 472000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 480000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 488000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 496000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 512000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 520000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 528000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 536000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 544000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 552000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 560000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 568000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 576000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 584000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 592000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 608000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 616000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 624000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 632000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 640000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 648000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |
| remove | NL-kabeltex | frequency 652000 | Kabeltex ended its television service on 1 December 2026 | https://www.kabeltex.nl/ (services ended on 1 December); https://www.texelsecourant.nl/nieuws/algemeen/337730/einde-aan-digitaal-tijdperk-kabeltex-over-maand-uit-de-lucht (30 October 2026) | no line matched |

### Cable: kept for now (0)

Lines of the previous cables.xml that their sources no longer give; they stay until they have been missing on 3 different days in a row (REMOVE_AFTER_DAYS).

None.

### Cable: services (0 providers)

No receiver scan with the opt-in for cable reported services of a provider in this run (services of receivers alone need receivers of 2 accounts).

### Cable: one file per source

| File | Providers | Transponders | Source | Licence |
|---|---|---|---|---|
| [sources/cables/at-kabelplus.xml](../sources/cables/at-kabelplus.xml) | 1 | 23 | [kabelplus, Programmliste TV-Programme digital (PDF)](https://www.kabelplus.at/kabelplus/media/Drucksorten/Programmlisten/Programme-digital_Sendeplatz.pdf), feed cables/at-kabelplus.json of the workflow cables-terrestrial-sources | no licence stated (© kabelplus GmbH); only facts are taken; Source: kabelplus |
| [sources/cables/at-kufnet.xml](../sources/cables/at-kufnet.xml) | 1 | 1 | [KufNet, TV FAQs (help page): start frequency only](https://www.kufnet.at/en/faqs/tv-faqs/), feed cables/at-kufnet.json of the maintainers | no licence stated (© Stadtwerke Kufstein); only facts are taken; Source: Stadtwerke Kufstein |
| [sources/cables/at-magenta.xml](../sources/cables/at-magenta.xml) | 9 | 9 | [Magenta Telekom, TV CI+ Modul Quickguide (PDF)](https://www.magenta.at/content/dam/magenta_at/pdfs/consumer/faq/Kurzanleitung_Magenta_CI-Modul.pdf), feed cables/at-magenta.json of the workflow cables-terrestrial-sources | no licence stated (© T-Mobile Austria GmbH); only facts are taken; Source: Magenta Telekom (T-Mobile Austria GmbH) |
| [sources/cables/at-rkm.xml](../sources/cables/at-rkm.xml) | 1 | 26 | [RKM Regional Kabel-TV Mölltal, TV Programmübersicht (PDF)](https://www.rkm.at/fernsehen-radio), feed cables/at-rkm.json of the workflow cables-terrestrial-sources | no licence stated (© RKM Regional Kabel-TV Mölltal); only facts are taken; Source: RKM Regional Kabel-TV Mölltal |
| [sources/cables/at-salzburgag.xml](../sources/cables/at-salzburgag.xml) | 1 | 10 | [Salzburg AG, Senderliste (HTML)](https://www.salzburg-ag.at/internet-tv-telefon/fuer-privat/tv/senderliste.html), feed cables/at-salzburgag.json of the workflow cables-terrestrial-sources | no licence stated (© Salzburg AG); only facts are taken; Source: Salzburg AG |
| [sources/cables/ax-alcom.xml](../sources/cables/ax-alcom.xml) | 1 | 32 | [Ålcom, Kanalplatser Kabel-TV (HTML)](https://www.alcom.ax/foretag/tv/kanalplatser-kabel-tv), feed cables/ax-alcom.json of the workflow cables-terrestrial-sources | no licence stated (© Ålcom); only facts are taken; Source: Ålcom |
| [sources/cables/be-telenet.xml](../sources/cables/be-telenet.xml) | 1 | 1 | [Telenet, "Hoe stem ik de zenders af op mijn Samsung-tv?" (PDF)](https://www2.telenet.be/content/dam/www-telenet-be/klantenservice/kijken/zenderszoekensamsung.pdf), feed cables/be-telenet.json of the workflow cables-terrestrial-sources | no licence stated (© Telenet BV); only facts are taken; Source: Telenet |
| [sources/cables/be-telenetcompact.xml](../sources/cables/be-telenetcompact.xml) | 1 | 1 | [Telenet, "Compact signaal instellen op je tv" (help page): start frequency only](https://www2.telenet.be/residential/nl/klantenservice/tv-en-entertainment/installatie/compact-signaal-instellen-op-je-tv/), feed cables/be-telenetcompact.json of the maintainers | © Telenet BV; only facts are taken; Source: Telenet |
| [sources/cables/be-voo.xml](../sources/cables/be-voo.xml) | 1 | 1 | [VOO, CI+ user guide (PDF)](https://assistance.voo.be/content/dam/voo/support/documents/2201_VOO_CI+_UG_FR_NL_DE.pdf), feed cables/be-voo.json of the workflow cables-terrestrial-sources | no licence stated (© VOO SA); only facts are taken; Source: VOO |
| [sources/cables/bg-vivacomcable.xml](../sources/cables/bg-vivacomcable.xml) | 1 | 1 | [Vivacom, rescan instructions for cable television (PDF): start frequency only](https://www.vivacom.bg/bg/files/21039-instrukcija-za-preskanirane.pdf), feed cables/bg-vivacomcable.json of the maintainers | no licence stated (© Vivacom); only facts are taken; Source: Vivacom |
| [sources/cables/ch-breitband.xml](../sources/cables/ch-breitband.xml) | 1 | 1 | [breitband.ch, Sendersuchlauf (help page): start frequency only](https://www.breitband.ch/sendersuchlauf), feed cables/ch-breitband.json of the maintainers | no licence stated (© ImproWare AG (breitband.ch)); only facts are taken; Source: ImproWare AG (breitband.ch) |
| [sources/cables/ch-leucom.xml](../sources/cables/ch-leucom.xml) | 2 | 2 | [Leucom, Digital-TV Suchlauf (help page): start frequencies only](https://www.leucom.ch/faqs/digital-tv/), feed cables/ch-leucom.json of the maintainers | © Leucom; only facts are taken; Source: Leucom |
| [sources/cables/ch-quickline.xml](../sources/cables/ch-quickline.xml) | 3 | 114 | [Quickline, Frequenzlisten of three partner networks (PDF)](https://www.quickline.ch/tv/frequenzlisten), feed cables/ch-quickline.json of the workflow cables-terrestrial-sources | no terms of use stated (© Quickline); only facts are taken; the symbol rate is from the lists of these networks in oe-alliance and dtv-scan-tables; Source: Quickline (symbol rate: oe-alliance and dtv-scan-tables) |
| [sources/cables/de-barmstedt.xml](../sources/cables/de-barmstedt.xml) | 1 | 30 | [Stadtwerke Barmstedt, Senderliste Digital (PDF)](https://www.stadtwerke-barmstedt.de/fileadmin/user_upload/PDF/Xitylight/Senderliste_digital.pdf), feed cables/de-barmstedt.json of the maintainers | © Stadtwerke Barmstedt; only facts are taken; Source: Stadtwerke Barmstedt |
| [sources/cables/de-dachau.xml](../sources/cables/de-dachau.xml) | 1 | 25 | [Dachau CityCom, Kabel TV-/Radio-Senderliste (PDF)](https://www.dachau-citycom.de/service-hilfe/downloadcenter), feed cables/de-dachau.json of the workflow cables-terrestrial-sources | imprint: the content of the site may not be copied or passed on for commercial purposes (© Dachau CityCom GmbH); only facts are taken; Source: Dachau CityCom GmbH |
| [sources/cables/de-dittersdorf.xml](../sources/cables/de-dittersdorf.xml) | 1 | 49 | [Antennengemeinschaft Dittersdorf, Kanalbelegungen (entered by hand)](https://www.antennengemeinschaft-dittersdorf.de/kanaele.htm), feed cables/de-dittersdorf.json of the maintainers | no terms of use stated; only facts are taken; Source: Antennengemeinschaft Dittersdorf |
| [sources/cables/de-engen.xml](../sources/cables/de-engen.xml) | 1 | 23 | [Stadtwerke Engen, Technische Programmliste (PDF)](https://www.stadtwerke-engen.de/produkte/kabelfernsehen/), feed cables/de-engen.json of the workflow cables-terrestrial-sources | imprint: the content of the site may not be copied or passed on for commercial purposes (© Stadtwerke Engen GmbH); only facts are taken; Source: Stadtwerke Engen GmbH |
| [sources/cables/de-komro.xml](../sources/cables/de-komro.xml) | 1 | 27 | [komro, Senderliste (PDF)](https://www.komro.net/sites/default/files/downloads/komro_senderliste_rosenheim.pdf), feed cables/de-komro.json of the maintainers | © komro GmbH; only facts are taken; Source: komro GmbH |
| [sources/cables/de-mdcc.xml](../sources/cables/de-mdcc.xml) | 2 | 69 | [MDCC, TV-Programmangebot und Frequenzliste (two PDFs)](https://www.mdcc.de/privatkunden/service/hilfe/downloadcenter), feed cables/de-mdcc.json of the workflow cables-terrestrial-sources | no terms of use stated (© MDCC GmbH); only facts are taken; Source: MDCC GmbH |
| [sources/cables/de-netcologne.xml](../sources/cables/de-netcologne.xml) | 1 | 36 | [NetCologne, digitale Kanalbelegung (PDF)](https://www.netcologne.de/cms/api/fileadmin/user_upload/privatkunden/pdf/programmbelegungen-senderlisten/digitale-kanalbelegung.pdf), feed cables/de-netcologne.json of the workflow cables-terrestrial-sources | no licence stated (© NetCologne GmbH); only facts are taken; the symbol rate is from the list of this network in oe-alliance; Source: NetCologne (symbol rate: oe-alliance) |
| [sources/cables/de-oschatz.xml](../sources/cables/de-oschatz.xml) | 1 | 37 | [Oschatzer Wohnstätten, Kabelfernsehanlage Oschatz (PDF)](https://www.oschatz-wohnen.de/service/kabelfernsehen), feed cables/de-oschatz.json of the maintainers | © Oschatzer Wohnstätten GmbH; only facts are taken; Source: Oschatzer Wohnstätten GmbH |
| [sources/cables/de-pyur.xml](../sources/cables/de-pyur.xml) | 1 | 35 | [PŸUR, Frequenzliste Backbone (PDF)](https://www.pyur.com/privat/fernsehen/senderliste), feed cables/de-pyur.json of the workflow cables-terrestrial-sources | no licence stated (© Tele Columbus AG); only facts are taken; Source: PŸUR (Tele Columbus AG) |
| [sources/cables/de-rftkabel.xml](../sources/cables/de-rftkabel.xml) | 1 | 32 | [RFT kabel, Senderliste (PDF)](https://www.rftkabel.de/files/content/Downloads%20NEU/Senderliste/Senderliste-BRB.pdf), feed cables/de-rftkabel.json of the workflow cables-terrestrial-sources | no licence stated (© RFT Kabel Brandenburg GmbH); only facts are taken; Source: RFT Kabel Brandenburg GmbH |
| [sources/cables/de-rkom.xml](../sources/cables/de-rkom.xml) | 3 | 120 | [R-KOM, Kanalbelegungsplan KabelTV of three areas (PDF)](https://www.r-kom.de/downloads), feed cables/de-rkom.json of the maintainers | © R-KOM; only facts are taken; Source: R-KOM |
| [sources/cables/de-wilhelmtel.xml](../sources/cables/de-wilhelmtel.xml) | 1 | 48 | [wilhelm.tel, Digitale TV-Senderliste mit Frequenzen (PDF)](https://www.wilhelm-tel.de/fileadmin/user_upload/Documents/Fernsehen/Digitale_Senderliste_mit_Frequenzen.pdf), feed cables/de-wilhelmtel.json of the workflow cables-terrestrial-sources | no licence stated (© wilhelm.tel GmbH); only facts are taken; Source: wilhelm.tel |
| [sources/cables/dk-aura.xml](../sources/cables/dk-aura.xml) | 1 | 1 | [AURA, Kabel-TV (help page): start frequency only](https://www.aura.dk/viden/tv-streaming/kabel-tv/), feed cables/dk-aura.json of the maintainers | no licence stated (© AURA); only facts are taken; Source: AURA |
| [sources/cables/dk-glenten.xml](../sources/cables/dk-glenten.xml) | 1 | 1 | [Glenten, Kanalsøgning på TV (help page): start frequency only](https://glenten.dk/om-glenten/guides/kanalsoegning-paa-tv-trin-for-trin-til-samsung-lg-m-fl/), feed cables/dk-glenten.json of the maintainers | no licence stated (© Glenten); only facts are taken; Source: Glenten |
| [sources/cables/dk-jordrup.xml](../sources/cables/dk-jordrup.xml) | 1 | 1 | [Jordrup Antenneforening (page of the association): start frequency only](https://jordrup.dk/jordrup-antenneforening/), feed cables/dk-jordrup.json of the maintainers | no licence stated (© Jordrup Antenneforening); only facts are taken; Source: Jordrup Antenneforening |
| [sources/cables/dtv-scan-tables.xml](../sources/cables/dtv-scan-tables.xml) | 94 | 1855 | [tvheadend/dtv-scan-tables](https://github.com/tvheadend/dtv-scan-tables) (branch tvheadend), dvb-c/: one file per provider or region | GPL-2.0, the licence of that repository |
| [sources/cables/ee-elisa.xml](../sources/cables/ee-elisa.xml) | 1 | 22 | [Elisa, Klassik kaabliga teenuse lisainfo (HTML)](https://www.elisa.ee/et/abi/abikeskus/televisioon/vanemad-tv-teenused/klassik/klassik-kaabliga-teenuse-lisainfo), feed cables/ee-elisa.json of the workflow cables-terrestrial-sources | no licence stated (© Elisa Eesti AS); only facts are taken; Source: Elisa Eesti |
| [sources/cables/fi-elisa.xml](../sources/cables/fi-elisa.xml) | 1 | 32 | [Elisa, Kaapeli-TV:n verkkomääritykset (HTML)](https://elisa.fi/asiakaspalvelu/tv-palvelut/verkkomaaritykset/), feed cables/fi-elisa.json of the workflow cables-terrestrial-sources | no licence stated (© Elisa Oyj); only facts are taken; Source: Elisa Oyj |
| [sources/cables/fi-kaisanet.xml](../sources/cables/fi-kaisanet.xml) | 1 | 31 | [Kaisanet, Kaapeli-TV kanavat (PDF)](https://www.kaisanet.fi/tv-viihde/kaapeli-tv/), feed cables/fi-kaisanet.json of the maintainers | © Kaisanet Oy; only facts are taken; the symbol rate is not from Kaisanet but from a post on darkball.net (10 December 2020), not confirmed by Kaisanet; Source: Kaisanet (symbol rate: darkball.net, not confirmed by Kaisanet) |
| [sources/cables/fi-lounea.xml](../sources/cables/fi-lounea.xml) | 8 | 291 | [Lounea, Kanavaniput & taajuudet Kaapeli-TV (PDF)](https://lounea.fi/fi/tuki-ja-ohjeet/palveluiden-kayttoohjeet-vikatilanteet/lounean-kaapeli-tvn-tekniset-tiedot-ja-alueelliset-sisallot/), feed cables/fi-lounea.json of the workflow cables-terrestrial-sources | no licence stated (© Lounea Oy); only facts are taken; Source: Lounea |
| [sources/cables/fi-mpy.xml](../sources/cables/fi-mpy.xml) | 1 | 36 | [MPY, kanavaniput ja taajuudet (PDF)](https://mpy.fi/wp-content/uploads/2022/09/mpy_ktv_kanavaniput_taajuudet_uusin.pdf), feed cables/fi-mpy.json of the maintainers | no terms for the content found; only facts are taken; Source: MPY |
| [sources/cables/fi-telia.xml](../sources/cables/fi-telia.xml) | 1 | 22 | [Telia, kaapeli-tv:n kanavapaikat ja -taajuudet (HTML)](https://www.telia.fi/asiakastuki/tv-ja-viihde/kanavapaikat), feed cables/fi-telia.json of the workflow cables-terrestrial-sources | no licence stated (© Telia Finland Oyj); only facts are taken; Source: Telia Finland |
| [sources/cables/hu-one.xml](../sources/cables/hu-one.xml) | 1 | 1 | [One, guide of the Mediacard (PDF): start frequency only](https://multimedia.one.hu/pdf/one/beuzemeles/tv/One-VF-MEDIACARD-hasznalati-utmutato-65x100-Online.pdf), feed cables/hu-one.json of the maintainers | © One Magyarország; only facts are taken; Source: One Magyarország |
| [sources/cables/hu-tarr.xml](../sources/cables/hu-tarr.xml) | 1 | 1 | [Tarr, Újrahangolás (HTML)](https://www.tarr.hu/lakossagi/ujrahangolas), feed cables/hu-tarr.json of the workflow cables-terrestrial-sources | no licence stated (© TARR Kft.); only facts are taken; Source: Tarr |
| [sources/cables/li-dorfnetz.xml](../sources/cables/li-dorfnetz.xml) | 1 | 31 | [Dorfnetz (TV-COM AG), TV-Senderliste mit Frequenzen (PDF)](https://dorfnetz.li/downloads/), feed cables/li-dorfnetz.json of the workflow cables-terrestrial-sources | no licence stated (© TV-COM AG); only facts are taken; Source: Dorfnetz (TV-COM AG) |
| [sources/cables/lt-balticum.xml](../sources/cables/lt-balticum.xml) | 1 | 1 | [Balticum TV, tuning of digital television in the city (PDF): start frequency only](https://www.balticum.lt/file/manual/Failai/skaitmenines-tv-derinimas-mieste.pdf), feed cables/lt-balticum.json of the maintainers | no licence stated (© Balticum TV); only facts are taken; Source: Balticum TV |
| [sources/cables/lt-balticumregion.xml](../sources/cables/lt-balticumregion.xml) | 1 | 1 | [Balticum TV, tuning of digital television outside the city (PDF): start frequency only](https://www.balticum.lt/file/manual/Failai/skaitmenines-tc-derinimas-uzmiestyje.pdf), feed cables/lt-balticumregion.json of the maintainers | no licence stated (© Balticum TV); only facts are taken; Source: Balticum TV |
| [sources/cables/mc-monacotelecom.xml](../sources/cables/mc-monacotelecom.xml) | 1 | 1 | [Monaco Telecom, universal television service (help page): start frequency only](https://monaco-telecom.mc/en/support-mt/television-support/the-universal-television-service-support/), feed cables/mc-monacotelecom.json of the maintainers | no licence stated (© Monaco Telecom); only facts are taken; Source: Monaco Telecom |
| [sources/cables/md-idc.xml](../sources/cables/md-idc.xml) | 1 | 23 | [IDC (Interdnestrcom), steps for migrating (PDF)](https://idc.md/support/tv/instructions), feed cables/md-idc.json of the maintainers | no terms for the content found (© IDC, all rights reserved); only facts are taken; Source: IDC (idc.md) |
| [sources/cables/mk-telekabel.xml](../sources/cables/mk-telekabel.xml) | 17 | 303 | [Telekabel, frequencies per town and premium channels (HTML)](https://telekabel.com.mk/frekvencii-po-gradovi/), feed cables/mk-telekabel.json of the workflow cables-terrestrial-sources | no licence stated (© Telekabel DOOEL); only facts are taken; Source: Telekabel |
| [sources/cables/nl-ziggo.xml](../sources/cables/nl-ziggo.xml) | 1 | 1 | [Ziggo, Frequentiewijziging (help page, the settings when the TV asks)](https://www.ziggo.nl/klantenservice/televisie-radio/frequentiewijziging), feed cables/nl-ziggo.json of the maintainers | no licence stated (© VodafoneZiggo); only facts are taken; Source: Ziggo |
| [sources/cables/pl-toya.xml](../sources/cables/pl-toya.xml) | 1 | 1 | [Toya, instructions for the CI+ module (PDF): start frequency only](https://toya.net.pl/dokumenty/pobierz/instrukcja-modulu-cam-toya-ci), feed cables/pl-toya.json of the maintainers | no licence stated (© Toya); only facts are taken; Source: Toya |
| [sources/cables/pl-zwmedia.xml](../sources/cables/pl-zwmedia.xml) | 1 | 32 | [ZW Media, Wymogi techniczne telewizji cyfrowej (DOCX)](https://zwmedia.pl/dokumenty/), feed cables/pl-zwmedia.json of the workflow cables-terrestrial-sources | no licence stated (© ZW Media); the site asks to name ZW Media, Zduńska Wola; only facts are taken; Source: ZW Media, Zduńska Wola |
| [sources/cables/ro-digi.xml](../sources/cables/ro-digi.xml) | 1 | 1 | [Digi, guide for scanning (PDF): start frequency only](https://www.digi.ro/grila), feed cables/ro-digi.json of the maintainers | © Digi Romania S.A.; only facts are taken; Source: Digi Romania |
| [sources/cables/scan-lists.xml](../sources/cables/scan-lists.xml) | 25 | 7916 | [curated/dvb-c/scan-lists.json](https://github.com/kevinrossnl/dvb-tuning/blob/main/curated/dvb-c/scan-lists.json): every channel that is possible, by calculation | GPL-2.0-or-later, the licence of this project |
| [sources/cables/se-koping.xml](../sources/cables/se-koping.xml) | 1 | 1 | [Köpings Kabel-TV, TV (help page): start frequency only](https://koping.net/tv/), feed cables/se-koping.json of the maintainers | no licence stated (© Köpings Kabel-TV); only facts are taken; Source: Köpings Kabel-TV |
| [sources/cables/si-telemach.xml](../sources/cables/si-telemach.xml) | 1 | 1 | [Telemach, guide of the D3 module (PDF): start frequency only](https://telemach.si/wp-content/uploads/2020/08/D3cam-navodila.pdf), feed cables/si-telemach.json of the maintainers | © Telemach; only facts are taken; Source: Telemach |
| [sources/cables/ua-maxnet.xml](../sources/cables/ua-maxnet.xml) | 1 | 6 | [Maxnet, Digital television DVB-C (HTML)](https://maxnet.ua/en/b2c/tsifrovoye-tv/), feed cables/ua-maxnet.json of the workflow cables-terrestrial-sources | no licence stated (© LLC MAXNET); only facts are taken; Source: Maxnet |


### Cable: age of the lists

The year in which the content of the providers last changed at the newest of their sources that has a date. It is never the day we read it. "Not known": no source says when, or it changed after the dates were last looked up. "Worked out": a list of every channel, made by this project.

| Last changed | Providers |
|---|---:|
| 2026 | 37 |
| 2022 | 1 |
| 2020 | 3 |
| 2018 | 2 |
| 2017 | 2 |
| 2016 | 3 |
| 2015 | 2 |
| 2013 | 10 |
| 2011 | 5 |
| 2010 | 4 |
| 2009 | 5 |
| 2008 | 6 |
| 2007 | 3 |
| 2006 | 2 |
| 2005 | 4 |
| 2004 | 5 |
| worked out | 22 |
| not known | 58 |

Old providers: 49, marked on the page of their country. Every source we name for them is more than 3 years without a change. Lists of every channel do not count.

### Cable: complete official lists (0)

A feed of an official list that covers every multiplex of its country (set per source) makes the lines that only the open lists (dtv-scan-tables) give in the regions it lists unconfirmed, when it voted in this run, was read at most 45 days ago (COMPLETE_FEED_MAX_AGE_DAYS), passes the guard against its baseline and is no list of one channel per site (unless its module declares fewer multiplexes in its country). They are left out of this run's result; a line of the previous file stays until it has been missing on REMOVE_AFTER_DAYS different days in a row ("kept for now" above). Regions the list does not know are not touched.

| Feed | Country | State | Read | Regions it lists | Lines unconfirmed |
|---|---|---|---|---|---|
| at-magenta | AT | not complete | 2026-12-21 | 9 | 0 |
| be-telenet | BE | not complete | 2026-12-21 | 1 | 0 |
| be-voo | BE | not complete | 2026-12-21 | 1 | 0 |
| fi-lounea | FI | not complete | 2026-12-21 | 8 | 0 |
| fi-telia | FI | not complete | 2026-12-21 | 1 | 0 |
| mk-telekabel | MK | not complete | 2026-12-21 | 17 | 0 |
| li-dorfnetz | LI | not complete | 2026-12-21 | 1 | 0 |
| nl-ziggo | NL | not complete | 2026-12-26 | 1 | 0 |
| at-kabelplus | AT | not complete | 2026-12-26 | 1 | 0 |
| at-kufnet | AT | not complete | 2026-12-23 | 1 | 0 |
| at-rkm | AT | not complete | 2026-12-26 | 1 | 0 |
| at-salzburgag | AT | not complete | 2026-12-26 | 1 | 0 |
| ax-alcom | AX | not complete | 2026-12-26 | 1 | 0 |
| be-telenetcompact | BE | not complete | 2026-12-26 | 1 | 0 |
| bg-vivacomcable | BG | not complete | 2026-12-23 | 1 | 0 |
| ch-breitband | CH | not complete | 2026-12-23 | 1 | 0 |
| ch-leucom | CH | not complete | 2026-12-26 | 2 | 0 |
| ch-quickline | CH | not complete | 2026-12-26 | 3 | 0 |
| de-barmstedt | DE | not complete | 2026-12-26 | 1 | 0 |
| de-dachau | DE | not complete | 2026-12-26 | 1 | 0 |
| de-dittersdorf | DE | not complete | 2026-12-23 | 1 | 0 |
| de-engen | DE | not complete | 2026-12-26 | 1 | 0 |
| de-komro | DE | not complete | 2026-12-26 | 1 | 0 |
| de-mdcc | DE | not complete | 2026-12-26 | 2 | 0 |
| de-netcologne | DE | not complete | 2026-12-26 | 1 | 0 |
| de-oschatz | DE | not complete | 2026-12-26 | 1 | 0 |
| de-pyur | DE | not complete | 2026-12-26 | 1 | 0 |
| de-rftkabel | DE | not complete | 2026-12-26 | 1 | 0 |
| de-rkom | DE | not complete | 2026-12-26 | 3 | 0 |
| de-wilhelmtel | DE | not complete | 2026-12-26 | 1 | 0 |
| dk-aura | DK | not complete | 2026-12-23 | 1 | 0 |
| dk-glenten | DK | not complete | 2026-12-23 | 1 | 0 |
| dk-jordrup | DK | not complete | 2026-12-23 | 1 | 0 |
| ee-elisa | EE | not complete | 2026-12-26 | 1 | 0 |
| fi-elisa | FI | not complete | 2026-12-26 | 1 | 0 |
| fi-kaisanet | FI | not complete | 2026-12-26 | 1 | 0 |
| fi-mpy | FI | not complete | 2026-12-24 | 1 | 0 |
| hu-one | HU | not complete | 2026-12-26 | 1 | 0 |
| hu-tarr | HU | not complete | 2026-12-26 | 1 | 0 |
| lt-balticum | LT | not complete | 2026-12-23 | 1 | 0 |
| lt-balticumregion | LT | not complete | 2026-12-23 | 1 | 0 |
| mc-monacotelecom | MC | not complete | 2026-12-23 | 1 | 0 |
| md-idc | MD | not complete | 2026-12-24 | 1 | 0 |
| pl-toya | PL | not complete | 2026-12-23 | 1 | 0 |
| pl-zwmedia | PL | not complete | 2026-12-26 | 1 | 0 |
| ro-digi | RO | not complete | 2026-12-26 | 1 | 0 |
| se-koping | SE | not complete | 2026-12-23 | 1 | 0 |
| si-telemach | SI | not complete | 2026-12-26 | 1 | 0 |
| ua-maxnet | UA | not complete | 2026-12-26 | 1 | 0 |



- Region IDs: 9 providers have an ID that curated/cables/region-ids.json does not record yet (dvbgen/region_ids.py; record them with scripts/results/region_ids.py): AX-alcom, AT-rkmmolltal, DE-dachaucitycom, DE-mdccmagdeburg, DE-mdccmagdeburgoldchannelraster, DE-stadtwerkeengen, DE-wilhelmtel, PL-zwmedia, UA-maxnet.

## Cable: not in the list of operators (35)

curated/cables/operators.json knows 104 of the 167 providers of this list; 28 were looked up and have no entry for a reason. Information only: a maintainer looks for the official page of the others (docs/sources/operators.md).

<details>
<summary>Show the 35 providers</summary>

| Provider | Name |
|---|---|
| `AT-allchannelsscanlist` | Austria: all possible channels |
| `AT-magentagraz` | Magenta Graz |
| `AT-magentaklagenfurtfriesach` | Magenta Klagenfurt, Friesach |
| `AT-magentalienz` | Magenta Lienz |
| `AT-magentaoberosterreichennstal` | Magenta Oberösterreich Ennstal |
| `AT-magentaoberosterreichwest` | Magenta Oberösterreich West |
| `AT-magentatirol` | Magenta Tirol |
| `AT-magentavorarlberg` | Magenta Vorarlberg |
| `AT-magentawien` | Magenta Wien |
| `AT-magentawrneustadtbaden` | Magenta Wr. Neustadt/Baden |
| `BE-allchannelsscanlist` | Belgium: all possible channels |
| `BR-allchannelsscanlist` | Brazil: all possible channels |
| `CH-allchannelsscanlist` | Switzerland: all possible channels |
| `DE-allchannelsscanlist` | Germany: all possible channels |
| `DE-mdccmagdeburgoldchannelraster` | MDCC Magdeburg (old channel raster) |
| `ES-allchannelsscanlist` | Spain: all possible channels |
| `FI-allchannelsscanlist` | Finland: all possible channels |
| `FI-louneaforssa` | Lounea Forssa |
| `FI-louneaharjavalta` | Lounea Harjavalta |
| `FI-louneahuittinen` | Lounea Huittinen |
| `FI-louneakaarinankeskusta` | Lounea Kaarinan keskusta |
| `FI-lounealohja` | Lounea Lohja |
| `FI-louneanokia` | Lounea Nokia |
| `FI-louneaoulainen` | Lounea Oulainen |
| `FI-louneaturenki` | Lounea Turenki |
| `FR-allchannelsscanlist` | France: all possible channels |
| `GB-allchannelsscanlist` | United Kingdom: all possible channels |
| `IE-allchannelsscanlist` | Ireland: all possible channels |
| `IL-allchannelsscanlist` | Israel: all possible channels |
| `MK-telekabelresen` | Telekabel Resen |
| `MK-telekabelvalandovo` | Telekabel Valandovo |
| `NL-allchannelsscanlist` | Netherlands: all possible channels |
| `PL-allchannelsscanlist` | Poland: all possible channels |
| `PT-allchannelsscanlist` | Portugal: all possible channels |
| `RO-allchannelsscanlist` | Romania: all possible channels |

</details>

<details>
<summary>Show the 28 providers without an entry for a reason</summary>

| Provider | Name | Why it has no entry |
|---|---|---|
| `AT-innsbruck` | Innsbruck | city name only: the provider cannot be told from the name |
| `AT-kabelbraunau` | Kabel Braunau | Kabel Braunau did not answer over https (connection refused); no official page to list |
| `AT-vienna` | Vienna | city name only: the provider cannot be told from the name |
| `CH-bernupccablecom` | Bern upc cablecom | UPC Cablecom is now Sunrise; Sunrise's cable support pages (channel list, channel search) answer 'page not found', and its channel list (sunrise.ch/en/internet-tv/channel-list) is for Sunrise TV (box, app), without frequencies and without a word on cable |
| `CH-oberwallisewcom` | Oberwallis ewcom | provider not found (no website under the name); possibly a Quickline partner in the Upper Valais, not proven |
| `CH-sionesr` | Sion esr | the Sion network belongs to the netplus group, but no official page with frequencies or a channel list for it was found |
| `CH-video2000` | Video2000 | provider's website does not answer over https (certificate error); no official page found |
| `CH-zuerichupccablecom` | Zuerich upc cablecom | UPC Cablecom is now Sunrise; Sunrise's cable support pages (channel list, channel search) answer 'page not found', and its channel list (sunrise.ch/en/internet-tv/channel-list) is for Sunrise TV (box, app), without frequencies and without a word on cable |
| `CZ-moravianet` | Moravianet | provider not found; no official page |
| `DE-berlin` | Berlin | city name only: several providers run cable networks in Berlin |
| `DE-brandenburghavel` | Brandenburg Havel | city name only: the provider cannot be told from the name (RFT kabel serves the town, but that is not proven for this list) |
| `DE-muenchen` | Muenchen | city name only: the provider cannot be told from the name |
| `DE-neftv` | Neftv | provider not found; its likely domain is for sale |
| `DK-aarhusantenneforening` | Aarhus Antenneforening | no official page found (the likely domains belong to other organisations) |
| `DK-copenhagenafdk` | Copenhagen AFDK | provider not identified: afdk.dk belongs to another organisation |
| `DK-odense` | Odense | city name only: the provider cannot be told from the name |
| `DK-stofa` | Stofa | Stofa is now Norlys; no Norlys page with cable frequencies or a cable channel list found (its cable TV pages give no scan settings) |
| `FI-htv` | HTV | provider not identified with certainty (possibly the former Helsinki cable company, now DNA); no official page |
| `FI-jkl` | jkl | abbreviation only (Jyväskylä?): the provider cannot be told from the name |
| `FI-joensuutikka` | Joensuu Tikka | provider not found; no official page |
| `FI-ttv` | TTV (FI) | abbreviation only: the provider cannot be told from the name |
| `FI-turku` | Turku | city name only: the provider cannot be told from the name |
| `FI-vaasaoncable` | vaasa oncable | provider not identified with certainty (an old Vaasa cable brand); no official page |
| `LU-ettelbruckace` | Ettelbruck ACE | no official page: the likely domain is parked |
| `NO-oslocanaldigital` | Oslo CanalDigital | the cable business of Canal Digital changed hands; the current provider of this list is not proven |
| `SE-comhem` | Com Hem (SWE) | Com Hem is now Tele2; no Tele2 page with cable frequencies or a full channel list found |
| `SE-gothnet` | Gothnet | no official page with frequencies or a channel list found |
| `SK-upc` | UPC | UPC Slovakia (bought by O2 Slovakia); upc.sk gives no frequencies or channel list to a script |

</details>

In `not_listed` and no longer needed there (gone, or recognised now): `AT-ggapratteln`, `AT-innline`, `AT-kabelvienna`, `AT-pircher`, `CH-cablecom`, `DE-aggrossschoenauev`, `DE-antennengemeinschaftmarbach`, `DE-antennentechnikweserems`, `DE-boschhamburg`, `DE-ewtbreitbandnetz`, `DE-faks`, `DE-jskdresden`, `DE-kabelberlin`, `DE-kabelcomrheinhessen`, `DE-kabelnetzguben`, `DE-kmsmuenchen`, `DE-lehrbaumkabeltv`, `DE-marienfeldmmduisburg`, `DE-martenstvhamburg`, `DE-netzwerksuche`, `DE-rksberlin`, `DE-wtcberlin`, `DE-wwzzug`, `FI-elmonet`, `IE-cablesurfdungarvan`, `IL-hot`, `NL-kabeltex`, `NL-kpnitnstelfortenevoverigeiptvprovidersvi`, `PL-ttv`.

In `other_keys` of a provider and no longer in this list: `AT-ainettelekommunikationsnetzwerk`, `AT-cablecomvorarlberg`, `AT-ktvkrems`, `AT-stadtwerkekapfenberghiway`, `AT-telesystemtirol`, `AT-tvnopp`, `AT-upckabelwien`, `BE-numericable`, `BE-voovod`, `BR-netbrasil`, `DE-kevagtelekomgmbhneuwiedkoblenz`, `DE-kevagtelekomgmbhwesterwaldkreis`, `DE-kksmoecklmittweida`, `DE-neuswmedianet`, `DE-telecolumbusberlin`, `DE-telecolumbusplauen`, `DE-vodafonekd`, `DE-vodafoneold`, `DE-wtnet`, `ES-ono`, `FI-dnawelho`, `FR-numericablereffreqxxx000`, `FR-numericablereffreqxxx000alternative`, `FR-numericablereffreqxxx125`, `FR-numericablereffreqxxx250`, `FR-numericablereffreqxxx375`, `GB-virginmediaallsystems`, `GB-virginmediaexcw`, `GB-virginmediapure`, `GB-virginmediatelewest`, `IE-virginmediabruteforce`, `NL-caiway2000hendrikidoambachtenalbrandswaa`, `NL-caiway2222krimpenadijssel`, `NL-caiway224922572273366765367244`, `NL-caiway4458hilvarenbeek`, `NL-caiway4683middengouda`, `NL-caiway5636loenen`, `NL-caiway62276228maassluis`, `NL-caiway7224ijsselstein`, `NL-caiway7524stkabeltelevisiebrabantgelderl`, `NL-caiway8387test`, `NL-cogas`, `NL-deltadoorlopendkanaalraster`, `NL-ziggodoorlopendkanaalraster`, `PT-noslisbon`, `PT-nowo`, `RO-digibucharest`.

## Output check: cables.xml (0)

Errors stop the publication: a line outside 47-999 MHz.

None.

## Plausibility: cables.xml (683)

Values of a line that can not exist together by the standards (dvbgen/plausibility.py). Impossible values are errors that stop the publication; the other checks are warnings only. Every line: "Check these lines" on the page of its country in reports/cables/.

| Check | Lines |
|---|---|
| carriers of one cable network less than 6 MHz apart | 677 |
| symbol rate too wide for an 8 MHz cable channel | 6 |
