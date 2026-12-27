# The run

Made 2026-12-27 22:24 UTC from main [c08162d3](https://github.com/kevinrossnl/dvb-tuning/commit/c08162d3e11eed556eeca48489ac97d74afa70f2), run [52180319783](https://github.com/kevinrossnl/dvb-tuning/actions/runs/52180319783).

How this run was made: the settings, the weight of every source, the exports to other formats and the load of the project.

## Run

- Date: 2026-12-27 22:24 UTC
- What changed since the previous run: [CHANGES.md](../CHANGES.md) (satellites.xml: no changes in this run (last change 2026-12-27 22:20 UTC); cables.xml: no changes in this run (last change 2026-12-27 21:33 UTC); terrestrial.xml: 1 region changed: 1 changed transponders on Russia: channels in use.; atsc.xml: no changes in this run (last change 2026-12-27 21:33 UTC))
- Lines of the feeds that are not for the lists: 3454 (analogue 19, data 4, feed 1011, implausible 67, inactive 103, planned 1206, regional 398, test 1, unlisted 452, unsupported 193), in [left-out.json](../metadata/left-out.json)
- Position check: [satellites-positions.md](satellites-positions.md) (210 OK, 1 ITU only)
- feed kingofsat: generated 2026-12-22 (weight 1); source read 2026-12-21 (6 days ago)
- feed lyngsat: generated 2026-12-27 (weight 1.5); source read 2026-12-27 (0 days ago)
- feed sat-si: generated 2026-12-22 (weight 1.5); source read 2026-12-22 (5 days ago)
- channel list settings-openpli-community: 2026-12-04, commit f5c0103e (weight 1.5)
- Receiver scans: 3
- Services: 52 groups in [../services/](../services/)
- cables.xml: 10999 transponders in 174 providers ([about this list](cables.md))
- terrestrial.xml: 14276 transponders in 1443 regions ([about this list](terrestrial.md))
- atsc.xml: 3299 transponders in 109 lists ([about this list](atsc.md))
- Satellite names: from curated/satellites/names.json (also order and flags), then the previous output, new positions from the heaviest source
- Positions: the previous output first; a new position goes to the nearest active object (ITU filing as fallback) (position gate: [about satellites.xml](satellites.md))
- Weights: receiver scans 3 together (one group vote: per field one value per account, then the value of a trusted account weighs 3, of other accounts 1, 2 or 3 by the number of accounts that agree; one other account alone only makes proposals; a scan counts for 90 days), lyngsat feed 1.5 (and enough alone for a transponder), channel lists 1.5 each when used, kingofsat feed 1, sat-si feed 1.5 (the operators' own lists from the signal; it only confirms: it adds no transponder and a value only it gives does not win), other feeds 1. maintainers' corrections 10 (curated/satellites/corrections.json; more than all others together). In the output: a transponder whose sources weigh 2 or more together (for example receivers plus any other source, or the KingOfSat feed plus a channel list), or that LyngSat lists. A transponder that only receivers report needs receivers of at least 2 accounts.
- dvbv5 export: 211 dvbv5 files written to formats/dvbv5/dvb-s; 174 files to formats/dvbv5/dvb-c; 1443 files to formats/dvbv5/dvb-t
- Neutrino export: formats/neutrino/satellites.xml; cables: 36 file(s); terrestrial: 84 files in formats/neutrino/terrestrial
- VDR export: 211 files to formats/vdr/dvb-s, 174 files to formats/vdr/dvb-c, 1443 files to formats/vdr/dvb-t; left out: 58 scrambled
- DVBViewer/TransEdit export: 147 files to formats/dvbviewer; left out: 40 duplicate, 46 multistream, 58 scrambled
- Kaffeine export: formats/kaffeine/scanfile.dvb with 211 satellite, 174 cable, 1443 terrestrial sections; left out: 34 duplicate, 46 multistream, 58 scrambled
- Satlink ST-6986 export: formats/satlink/user_db.bin with 87 satellites and 1623 transponders; left out: 12 T2MI, 106 duplicate, 1 modulation, 8 multistream, 218 no room, 19 scrambled, 76 symbol rate
- Satlook Micro export: formats/satlook: transponders: 78 in europe.smd, 100 in middle-east-africa.smd, 100 in asia-pacific.smd, 63 in americas.smd; left out: 2648 DVB-S2, 13 FEC, 1 duplicate, 70 symbol rate

## Monitoring

Load of the project in the 24 hours before 2026-12-27 22:25 UTC (information only; an issue with the label monitoring opens when a value is past its threshold, see scripts/results/monitor.py).

| What | Value | Threshold |
|---|---|---|
| Pull requests | 0 | more than 200 |
| Failed automatic merges | 0 | more than 5 |
| API requests left this hour | 4994 of 5000 | less than 0.2 |
| Jobs, wait for a runner | 10 runs, median 0.2 min, longest 0.3 min | more than 30 |
| Size of the repository | 12.3 MB | more than 1000 |
| Results runs that published, start to end (median) | 10.2 min | more than 15 |

The results branch as the run before published it (thresholds: scripts/checks/perf-budgets.json):

| Folder | Files | Size |
|---|---:|---:|
| formats/dvbv5 | 1831 | 8.0 MB |
| formats/dvbviewer | 3 | 0.0 MB |
| formats/enigma2 | 337 | 6.2 MB |
| formats/kaffeine | 3 | 0.1 MB |
| formats/neutrino | 124 | 7.0 MB |
| formats/satlink | 5 | 0.1 MB |
| formats/satlook | 8 | 0.1 MB |
| formats/vdr | 1831 | 3.7 MB |
| metadata | 20 | 4.5 MB (past the threshold) |
| provenance | 274 | 8.1 MB |
| reports | 313 | 2.6 MB |
| services | 212 | 4.2 MB |
| sources | 121 (past the threshold) | 7.4 MB |
| state | 6 | 0.0 MB |
| top level | 6 | 0.1 MB |
| total | 5094 | 52.2 MB |

Not measured: silent_sources: KeyError
