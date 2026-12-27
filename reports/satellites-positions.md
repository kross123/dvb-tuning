# Position check

Made 2026-12-27 22:24 UTC from main [c08162d3](https://github.com/kevinrossnl/dvb-tuning/commit/c08162d3e11eed556eeca48489ac97d74afa70f2), run [52180319783](https://github.com/kevinrossnl/dvb-tuning/actions/runs/52180319783).

This report changes nothing in satellites.xml. It compares every position in satellites.xml (the C/Ku/Ka step of 0.1 degree undone) with three independent sources. The same data drives the position gate of the run: new positions without an active object or ITU filing are held back ("Positions to review" in README.md), see docs/how-it-works/.

Generated: 2026-12-27 22:24 UTC

## Sources

- ITU filings: 2696 filings, SNS-ref-list-2025-annexes.xlsx, downloaded 2026-12-13; derived list of 2026-12-13 (the downloaded file is not in the cache)
- CelesTrak active geostationary objects: 410 geostationary objects, elements downloaded 2026-12-27 11:58 UTC, longitudes for 2026-12-27 22:24 UTC; derived list of 2026-12-27 (the downloaded file is not in the cache)
- Operator fleet lists: 20 operators, 166 satellites; 20 of 20 lists compared with the operator's fleet page by hand (2026-12-13)

Tolerances: ITU filings within 0.5 degree, active objects and operator mentions within 0.3 degree. Geostationary: eccentricity at most 0.01, inclination at most 3.0 degrees, drift at most 0.5 degree per day.

## Summary

- no active object found: 0
- ITU only: 1
- unknown: 0
- OK: 210

## Positions

Problems first. Status: OK = an active geostationary object is there; ITU only = a filing but no active object; no active object found = neither; unknown = CelesTrak was not checked.

| Position | Satellite | Status | Active objects | ITU filings | Operators |
|---|---|---|---|---|---|
| 86.5E Ku (865) | 86.5E KazSat 2 | ITU only | - | 19: AMS-C12-87E, F-SAT-N7-87E, FY-2B (+16) | - |
| 177.0W C (-1771) | 177.0W C-band NSS 9 | OK | 2: NSS-9, YAMAL 300K | 13: FLTSATCOM-C W PAC-2, INTELSAT IBS 183E, INTELSAT5 183E (+10) | Gazprom Space Systems: Yamal 300K, SES: NSS-9 |
| 139.0W C (-1391) | 139.0W C-band SES 22 | OK | 1: SES-22 | 6: F-SAT-N11-139W, F-SAT-N4-139W, F-SAT-N4-139W_1 (+3) | SES: SES-22 |
| 135.0W C (-1351) | 135.0W C-band SES 19 | OK | 3: AMC-6, SES-19, WGS F6 (USA 244) | 8: DIMENSION-7, LUX-G15-37, LUX-G16-37 (+5) | SES: SES-19 |
| 133.0W C (-1331) | 133.0W C-band Galaxy 33 | OK | 1: GALAXY 33 (G-33) | 7: F-SAT-N4-133W, F-SAT-N8-133W, USASAT-22A (+4) | Intelsat (part of SES since 2025): Galaxy 33 |
| 133.0W Ku (-1330) | 133.0W Ku-band Galaxy 33 | OK | 1: GALAXY 33 (G-33) | 7: F-SAT-N4-133W, F-SAT-N8-133W, USASAT-22A (+4) | Intelsat (part of SES since 2025): Galaxy 33 |
| 131.0W C (-1311) | 131.0W C-band SES 21 | OK | 1: SES-21 | 7: DIMENSION-6, HISPASAT-1-131W, HISPASAT-2-131W (+4) | SES: SES-21 |
| 127.0W C (-1271) | 127.0W C-band Galaxy 37/Horizons 4 | OK | 1: GALAXY 37 (G-37) | 9: N-SAT-127W, N-SAT-Y18-127W, N-SAT-Y22-127W (+6) | Intelsat (part of SES since 2025): Galaxy 37 |
| 125.0W C (-1251) | 125.0W C-band Galaxy 30 | OK | 1: GALAXY 30 (G-30) | 7: AM-SAT 125W, CHNNEWSAT-G2-125W, USASAT-22B (+4) | Intelsat (part of SES since 2025): Galaxy 30 |
| 123.0W C (-1231) | 123.0W C-band Galaxy 18 | OK | 1: GALAXY 18 (G-18) | 8: CD-SAT 123.1W, INMARSAT-8-123W1, MADAR-123W-2 (+5) | Intelsat (part of SES since 2025): Galaxy 18 |
| 123.0W Ku (-1230) | 123.0W Ku-band Galaxy 18 | OK | 1: GALAXY 18 (G-18) | 8: CD-SAT 123.1W, INMARSAT-8-123W1, MADAR-123W-2 (+5) | Intelsat (part of SES since 2025): Galaxy 18 |
| 121.0W C (-1211) | 121.0W C-band Galaxy 31 | OK | 1: GALAXY 31 (G-31) | 3: DIMENSION-10, PACSTAR-L4, USASAT-23G | Intelsat (part of SES since 2025): Galaxy 31 |
| 119.0W Ku (-1190) | 119.0W Anik F3 & T8 & EchoStar 14 | OK | 3: DIRECTV 8, ECHOSTAR 14, ECHOSTAR 15 | 6: ANIK E-D, ANIK-F3R, CANSAT KA-5 (+3) | EchoStar: EchoStar 14, EchoStar: EchoStar 15, Telesat: Anik F3 |
| 116.9W C (-1170) | 116.9W C-band Eutelsat 117 West A/B | OK | 2: EUTELSAT 117 WEST A, EUTELSAT 117 WEST B | 7: EG-SAT-117W, F-SAT-N11-117W, F-SAT-N7-117W (+4) | Eutelsat: Eutelsat 117 West A, Eutelsat: Eutelsat 117 West B |
| 116.9W Ku (-1169) | 116.9W Ku-band Eutelsat 117 West A/B | OK | 2: EUTELSAT 117 WEST A, EUTELSAT 117 WEST B | 7: EG-SAT-117W, F-SAT-N11-117W, F-SAT-N7-117W (+4) | Eutelsat: Eutelsat 117 West A, Eutelsat: Eutelsat 117 West B |
| 114.9W C (-1150) | 114.9W C-band Eutelsat 115 West B | OK | 3: EUTELSAT 115 WEST B, MEXSAT 3, VIASAT-1 | 7: CANSAT-17, IOMSAT-11A, MEXSAT 114.9 KU EXT (+4) | Eutelsat: Eutelsat 115 West B |
| 114.9W Ku (-1149) | 114.9W Ku-band Eutelsat 115 West B | OK | 3: EUTELSAT 115 WEST B, MEXSAT 3, VIASAT-1 | 7: CANSAT-17, IOMSAT-11A, MEXSAT 114.9 KU EXT (+4) | Eutelsat: Eutelsat 115 West B |
| 110.0W Ku (-1100) | 110.0W EchoStar 11 | OK | 3: ECHOSTAR 11, ECHOSTAR 23, ECHOSTAR 25 | 2: USABSS-30, USABSS-6 | EchoStar: EchoStar 11, EchoStar: EchoStar 23, EchoStar: EchoStar 25 |
| 107.3W C (-1074) | 107.3W C-band Anik F1R/G1 | OK | 2: ANIK G1, ECHOSTAR 17 | 15: ANIK E-A, ANIK-F1, CAN-BSS36 (+12) | Telesat: Anik F1R, Telesat: Anik G1 |
| 105.0W C (-1051) | 105.0W C-band EchoStar 105/SES 11 | OK | 2: AMC-15, SES-11 (ECHOSTAR 105) | 9: FLTSATCOM-C E PAC-1, GIBSAT A1, GOES-2-104.5W (+6) | SES: SES-11 |
| 105.0W Ku (-1050) | 105.0W Ku-band EchoStar 105/SES 11 | OK | 2: AMC-15, SES-11 (ECHOSTAR 105) | 9: FLTSATCOM-C E PAC-1, GIBSAT A1, GOES-2-104.5W (+6) | SES: SES-11 |
| 102.9W Ka (-1031) | 102.9W Ka-band T12 & SES 18 | OK | 5: DIRECTV 12, DIRECTV 15, SES-18 (+2) | 7: CAN-BSS19, COLSAT-2A, USABSN-12A (+4) | SES: SES-18, SES: SES-20, SES: SES-3 |
| 102.9W C (-1030) | 102.9W C-band T12 & SES 18 | OK | 5: DIRECTV 12, DIRECTV 15, SES-18 (+2) | 7: CAN-BSS19, COLSAT-2A, USABSN-12A (+4) | SES: SES-18, SES: SES-20, SES: SES-3 |
| 100.9W C (-1010) | 100.9W C-band T16 & SES 1 | OK | 2: AT&T T-16, SES-1 | 9: ACS-1, MCS-1, MSV-1A (+6) | SES: SES-1 |
| 100.9W Ku (-1009) | 100.9W Ku-band T16 & SES 1 | OK | 2: AT&T T-16, SES-1 | 9: ACS-1, MCS-1, MSV-1A (+6) | SES: SES-1 |
| 99.1W C (-992) | 99.1W C-band Galaxy 16 & T11/T14 | OK | 3: DIRECTV 11, DIRECTV 14, GALAXY 16 (G-16) | 9: CHNHTSAT-99.5W, ODYSSEY-99W, QATARSAT-G5-99W (+6) | Intelsat (part of SES since 2025): Galaxy 16 |
| 99.1W Ku (-991) | 99.1W Ku-band Galaxy 16 & T11/T14 | OK | 3: DIRECTV 11, DIRECTV 14, GALAXY 16 (G-16) | 9: CHNHTSAT-99.5W, ODYSSEY-99W, QATARSAT-G5-99W (+6) | Intelsat (part of SES since 2025): Galaxy 16 |
| 97.0W C (-971) | 97.0W C-band Galaxy 19 | OK | 2: ECHOSTAR 19, GALAXY 19 (G-19) | 8: ODYSSEY-97W, RAGGIANA-5, USASAT-24D (+5) | Intelsat (part of SES since 2025): Galaxy 19 |
| 97.0W Ku (-970) | 97.0W Ku-band Galaxy 19 | OK | 2: ECHOSTAR 19, GALAXY 19 (G-19) | 8: ODYSSEY-97W, RAGGIANA-5, USASAT-24D (+5) | Intelsat (part of SES since 2025): Galaxy 19 |
| 93.1W C (-932) | 93.1W C-band Galaxy 35 | OK | 1: GALAXY 35 (G-35) | 10: CHNSAT-A-93.5W, ICO-G, MADAR-93W-2 (+7) | Intelsat (part of SES since 2025): Galaxy 35 |
| 91.0W C (-911) | 91.0W C-band Galaxy 32 & Nimiq 6 | OK | 3: GALAXY 32 (G-32), INTELSAT 40E (IS-40E), NIMIQ 6 | 13: CAN-BSS2 TTAC, CAN-BSS31, CANSAT-70 (+10) | Intelsat (part of SES since 2025): Galaxy 32, Intelsat (part of SES since 2025): Intelsat 40e, Telesat: Nimiq 6 |
| 89.0W C (-891) | 89.0W C-band Galaxy 36 | OK | 2: GALAXY 36 (G-36), VIASAT-3 F1 | 9: B-SAT-89W, CHNHTSAT-88.5W, GOES-5-89.5W (+5) | Intelsat (part of SES since 2025): Galaxy 36 |
| 87.1W C (-872) | 87.1W C-band SES 2 & TKSat 1 | OK | 2: SES-2, TKSAT-1 (TUPAC KATARI) | 10: LUX-G12-45, LUX-G15-45, LUX-G16-45 (+7) | SES: SES-2 |
| 87.1W Ku (-871) | 87.1W Ku-band SES 2 & TKSat 1 | OK | 2: SES-2, TKSAT-1 (TUPAC KATARI) | 10: LUX-G12-45, LUX-G15-45, LUX-G16-45 (+7) | SES: SES-2 |
| 84.0W C (-841) | 84.0W C-band Star One D1 | OK | 1: STAR ONE D1 | 7: B-SAT P, B-SAT-1N-1, B-SAT-1N-2 (+4) | Star One: Star One D1 (uncertain) |
| 81.0W Ku (-810) | 81.0W Arsat 2 | OK | 1: ARSAT 2 | 6: ARSAT-D, ARSAT-M, ARSAT-N (+3) | - |
| 78.8W Ku (-788) | 78.8W Sky Mexico 1 | OK | 2: SKY MEXICO-1, VIASAT-3 F2 | 10: HISPASAT-1-79W, HISPASAT-3-79W, HISPASAT-75A (+7) | - |
| 77.0W Ku (-770) | 77.0W QuetzSat 1 | OK | 2: HULIANWAN GAOGUI-03 (HG-03), QUETZSAT 1 | 11: CNSAT-76.5W, HISPASAT-1-77W, HISPASAT-2-77W (+8) | - |
| 75.0W C (-751) | 75.0W C-band Star One C3 | OK | 3: GOES 19, SGDC, STAR ONE C3 | 10: B-SAT-1S, B-SAT-1S-1, B-SAT-S (+7) | Star One: Star One C3 (uncertain) |
| 73.9W Ku (-739) | 73.9W Hispasat 74W-1 | OK | 1: AMAZONAS 4A | 4: HISPASAT-2-74W, HISPASAT-86A, NSS-G10-74W (+1) | Hispasat: Hispasat 74W-1 |
| 72.7W Ku (-727) | 72.7W Nimiq 5 | OK | 1: NIMIQ 5 | 5: B-SAT-72.5W, CHINASAT-G-72.6W, GIBSAT-72.5W (+2) | Telesat: Nimiq 5 |
| 71.8W Ku (-718) | 71.8W Arsat 1 | OK | 2: AMAZONAS 2, ARSAT 1 | 9: ARSAT-O, F-SAT-N8-72W, GIBSAT-72W-B (+6) | Hispasat: Hispasat 72W-1 |
| 70.0W C (-701) | 70.0W C-band Star One C4/D2 | OK | 3: STAR ONE C4, STAR ONE D2, VIASAT-2 | 11: B-SAT-1C, B-SAT-1C-2, B-SAT-1C-3 (+8) | Star One: Star One C4, Star One: Star One D2 |
| 70.0W Ku (-700) | 70.0W Ku-band Star One C4/D2 | OK | 3: STAR ONE C4, STAR ONE D2, VIASAT-2 | 11: B-SAT-1C, B-SAT-1C-2, B-SAT-1C-3 (+8) | Star One: Star One C4, Star One: Star One D2 |
| 67.0W Ku (-670) | 67.0W SES 10 | OK | 2: SES-10, SES-17 | 5: LUX-G11-49, LUX-G11-49-1, LUX-G8-47 (+2) | SES: SES-10, SES: SES-17 |
| 65.1W C (-652) | 65.1W C-band Eutelsat 65 West A | OK | 2: EUTELSAT 65 WEST A, STAR ONE C2 | 11: B-SAT-1R, B-SAT-1R-1, B-SAT-1R-2 (+8) | Eutelsat: Eutelsat 65 West A, Star One: Star One C2 |
| 65.1W Ku (-651) | 65.1W Ku-band Eutelsat 65 West A | OK | 2: EUTELSAT 65 WEST A, STAR ONE C2 | 11: B-SAT-1R, B-SAT-1R-1, B-SAT-1R-2 (+8) | Eutelsat: Eutelsat 65 West A, Star One: Star One C2 |
| 63.0W Ku (-630) | 63.0W Telstar 19 Vantage | OK | 1: TELSTAR 19V | 5: B-SAT I, B-SAT-1I-1, B-SAT-63W (+2) | Telesat: Telstar 19 Vantage |
| 61.5W Ku (-615) | 61.5W EchoStar 16 | OK | 2: ECHOSTAR 16, ECHOSTAR 18 | 9: B-SAT-1Q, B-SAT-61W, B-SAT-Q (+6) | EchoStar: EchoStar 16, EchoStar: EchoStar 18 |
| 61.0W C (-611) | 61.0W C-band Amazonas 3/5/Nexus | OK | 3: AMAZONAS 3, AMAZONAS 5, AMAZONAS NEXUS | 9: B-SAT-1Q, B-SAT-61W, B-SAT-Q (+6) | Hispasat: Amazonas 3, Hispasat: Amazonas 5, Hispasat: Amazonas Nexus |
| 61.0W Ku (-610) | 61.0W Ku-band Amazonas 3/5/Nexus | OK | 3: AMAZONAS 3, AMAZONAS 5, AMAZONAS NEXUS | 9: B-SAT-1Q, B-SAT-61W, B-SAT-Q (+6) | Hispasat: Amazonas 3, Hispasat: Amazonas 5, Hispasat: Amazonas Nexus |
| 58.0W C (-581) | 58.0W C-band Intelsat 21 | OK | 1: INTELSAT 21 (IS-21) | 13: AMS-A12-58W, ARRAKIS-4, ARSAT-P (+10) | Intelsat (part of SES since 2025): Intelsat 21 |
| 58.0W Ku (-580) | 58.0W Ku-band Intelsat 21 | OK | 1: INTELSAT 21 (IS-21) | 13: AMS-A12-58W, ARRAKIS-4, ARSAT-P (+10) | Intelsat (part of SES since 2025): Intelsat 21 |
| 55.5W C (-556) | 55.5W C-band Intelsat 34 | OK | 1: INTELSAT 34 (IS-34) | 8: F-SAT-N7-55.5W, INMARSAT-KA 55W, INTELSAT7 304.5E (+5) | Intelsat (part of SES since 2025): Intelsat 34 |
| 53.0W Ku (-530) | 53.0W Intelsat 23 | OK | 1: INTELSAT 23 (IS-23) | 13: B-SAT-53W, HISPASAT-1-52.5W, HISPASAT-3-52.5W (+10) | Intelsat (part of SES since 2025): Intelsat 23 |
| 47.5W C (-476) | 47.5W C-band SES 14 | OK | 1: SES-14 | 6: B-SAT-1W, B-SAT-1W-2, IK-47.5W (+3) | SES: SES-14 |
| 45.0W C (-451) | 45.0W C-band Intelsat 14 | OK | 1: INTELSAT 14 (IS-14) | 11: AMS-A13-45.25W, B-SAT-3A-2 TT&C, CHNNEWSAT-G2-44.5W (+8) | Intelsat (part of SES since 2025): Intelsat 14 |
| 45.0W Ku (-450) | 45.0W Ku-band Intelsat 14 | OK | 1: INTELSAT 14 (IS-14) | 11: AMS-A13-45.25W, B-SAT-3A-2 TT&C, CHNNEWSAT-G2-44.5W (+8) | Intelsat (part of SES since 2025): Intelsat 14 |
| 43.1W Ku (-431) | 43.1W Sky Brasil 1 | OK | 1: INTELSAT 32E (IS-32E) | 9: MADAR-43W-3, MADAR-43W-4, USASAT-25C (+6) | Intelsat (part of SES since 2025): Intelsat 32e |
| 40.5W C (-406) | 40.5W C-band SES 6 | OK | 1: SES-6 | 17: INTELSAT IBS 319.5E, INTELSAT K 319.5E, INTELSAT5A 319.5E (+14) | SES: SES-6 |
| 40.5W Ku (-405) | 40.5W Ku-band SES 6 | OK | 1: SES-6 | 17: INTELSAT IBS 319.5E, INTELSAT K 319.5E, INTELSAT5A 319.5E (+14) | SES: SES-6 |
| 37.5W C (-376) | 37.5W C-band NSS 10 | OK | 1: TELSTAR 11N | 11: EG-SAT-38W, EG-SAT-38W-G2, GENESIS-17 (+8) | Telesat: Telstar 11N |
| 37.5W Ku (-375) | 37.5W Telstar 11N | OK | 1: TELSTAR 11N | 11: EG-SAT-38W, EG-SAT-38W-G2, GENESIS-17 (+8) | Telesat: Telstar 11N |
| 34.5W C (-346) | 34.5W C-band Intelsat 35e | OK | 1: INTELSAT 35E (IS-35E) | 11: INTELSAT6 325.5E, INTELSAT7 325.5E, INTELSAT8 325.5E (+8) | Intelsat (part of SES since 2025): Intelsat 35e |
| 34.5W Ku (-345) | 34.5W Ku-band Intelsat 35e | OK | 1: INTELSAT 35E (IS-35E) | 11: INTELSAT6 325.5E, INTELSAT7 325.5E, INTELSAT8 325.5E (+8) | Intelsat (part of SES since 2025): Intelsat 35e |
| 30.0W Ku (-300) | 30.0W Hispasat 30W-5/30W-6 | OK | 3: HISPASAT 30W-5, HISPASAT 30W-6, SPAINSAT | 30: HISPASAT-1, HISPASAT-10A, HISPASAT-10A_1 (+27) | Hispasat: Hispasat 30W-5, Hispasat: Hispasat 30W-6 |
| 24.5W Ku (-245) | 24.5W Alcomsat 1 | OK | 1: ASTRA 1L | 13: ALCOMSAT-24.8W, F-SAT-N8-24.5W, GALS-9 (+10) | SES: Astra 1L |
| 22.0W C (-221) | 22.0W C-band SES 4 | OK | 1: SES-4 | 17: DIMENSION-2, EG-SAT-22W, EG-SAT-22W-G2 (+14) | SES: SES-4 |
| 22.0W Ku (-220) | 22.0W Ku-band SES 4 | OK | 1: SES-4 | 17: DIMENSION-2, EG-SAT-22W, EG-SAT-22W-G2 (+14) | SES: SES-4 |
| 18.0W C (-181) | 18.0W C-band Intelsat 37e | OK | 1: INTELSAT 37E (IS-37E) | 10: INTELSAT7 342E, INTELSAT8 342E, INTELSAT9 342E (+7) | Intelsat (part of SES since 2025): Intelsat 37e |
| 18.0W Ku (-180) | 18.0W Ku-band Intelsat 37e | OK | 1: INTELSAT 37E (IS-37E) | 10: INTELSAT7 342E, INTELSAT8 342E, INTELSAT9 342E (+7) | Intelsat (part of SES since 2025): Intelsat 37e |
| 15.0W Ku (-150) | 15.0W Telstar 12 Vantage | OK | 1: TELSTAR 12V | 7: FLTSATCOM-C E ATL-2, GOMS-14.5W, IOMSAT-2A2 (+4) | Telesat: Telstar 12 Vantage |
| 14.0W C (-141) | 14.0W C-band Express AM8 | OK | 1: EXPRESS-AM8 | 8: EXPRESS-2, EXPRESS-2B, FOTON-1 (+5) | RSCC: Express AM8 |
| 14.0W Ku (-140) | 14.0W Ku-band Express AM8 | OK | 1: EXPRESS-AM8 | 8: EXPRESS-2, EXPRESS-2B, FOTON-1 (+5) | RSCC: Express AM8 |
| 8.0W C (-81) | 8.0W C-band Eutelsat 8 West B | OK | 1: EUTELSAT 8 WEST B | 13: CHE-SAT-8W, F-SAT-KU-E-8W, F-SAT-N-E-8W (+10) | Eutelsat: Eutelsat 8 West B |
| 8.0W Ku (-80) | 8.0W Ku-band Eutelsat 8 West B | OK | 1: EUTELSAT 8 WEST B | 13: CHE-SAT-8W, F-SAT-KU-E-8W, F-SAT-N-E-8W (+10) | Eutelsat: Eutelsat 8 West B |
| 7.0W Ka (-72) | 7.0W Ka-band Nilesat 201/301 & Eutelsat 7 West A | OK | 2: NILESAT 201, NILESAT 301 | 12: AMS-B12-7W, EGJAN1A, EGY-N-SAT (+9) | Eutelsat: Eutelsat 7 West A, Nilesat: Nilesat 201, Nilesat: Nilesat 301 |
| 7.0W Ku (-70) | 7.0W Ku-band Nilesat 201/301 & Eutelsat 7 West A | OK | 2: NILESAT 201, NILESAT 301 | 12: AMS-B12-7W, EGJAN1A, EGY-N-SAT (+9) | Eutelsat: Eutelsat 7 West A, Nilesat: Nilesat 201, Nilesat: Nilesat 301 |
| 5.0W Ku (-50) | 5.0W Eutelsat 5 West B | OK | 1: EUTELSAT 5 WEST B | 17: BRSAT-5.3W, F-SAT-KU-E-5W, F-SAT-N-E-5W (+14) | Eutelsat: Eutelsat 5 West B |
| 4.0W Ku (-40) | 4.0W Dror 1 | OK | 1: DROR 1 | 5: AMOS 1-B, AMOS 2-B, AMOS 3-A (+2) | - |
| 3.0W C (-31) | 3.0W C-band ABS 3A | OK | 1: ABS-3A | 8: GALS-11, INTERSPUTNIK-3W, INTERSPUTNIK-3W-CK (+5) | ABS: ABS-3A |
| 3.0W Ku (-30) | 3.0W Ku-band ABS 3A | OK | 1: ABS-3A | 8: GALS-11, INTERSPUTNIK-3W, INTERSPUTNIK-3W-CK (+5) | ABS: ABS-3A |
| 0.8W C (-9) | 0.8W C-band Thor 5/6/7 & Intelsat 10-02 | OK | 5: INTELSAT 10-02, MEV-2, THOR 5 (+2) | 15: BIFROST-0.8W-2010, BIFROST-0.8W-2010-KA, BIFROST-0.8W-2020 (+12) | Intelsat (part of SES since 2025): Intelsat 10-02, Space Norway (Telenor Satellite): Thor 5, Space Norway (Telenor Satel |
| 0.8W Ku (-8) | 0.8W Ku-band Thor 5/6/7 & Intelsat 10-02 | OK | 5: INTELSAT 10-02, MEV-2, THOR 5 (+2) | 15: BIFROST-0.8W-2010, BIFROST-0.8W-2010-KA, BIFROST-0.8W-2020 (+12) | Intelsat (part of SES since 2025): Intelsat 10-02, Space Norway (Telenor Satellite): Thor 5, Space Norway (Telenor Satel |
| 1.9E Ku (19) | 1.9E BulgariaSat 1 | OK | 1: BULGARIASAT-1 | 8: BUL-TTC-1.9E, BULSAT-1.9E, BULSAT-BSS-1.2W-W (+5) | - |
| 3.0E Ku (30) | 3.0E Ku-band Eutelsat 3B & Rascom QAF 1R | OK | 2: EUTELSAT 3B, RASCOM-QAF 1R | 16: F-SAT-B1-E-3E, F-SAT-N-E-3E, F-SAT-N10-3E (+13) | Eutelsat: Eutelsat 3B |
| 3.0E C (31) | 3.0E C-band Eutelsat 3B & Rascom QAF 1R | OK | 2: EUTELSAT 3B, RASCOM-QAF 1R | 16: F-SAT-B1-E-3E, F-SAT-N-E-3E, F-SAT-N10-3E (+13) | Eutelsat: Eutelsat 3B |
| 4.8E Ku (48) | 4.8E Ku-band Astra 4A & SES 5 | OK | 2: ASTRA 4A, SES-5 | 14: CHNSAT-C-4.5E, LUX-G3-2, LUX-G6-2-E (+11) | SES: Astra 4A, SES: SES-5 |
| 4.8E C (49) | 4.8E C-band Astra 4A & SES 5 | OK | 2: ASTRA 4A, SES-5 | 14: CHNSAT-C-4.5E, LUX-G3-2, LUX-G6-2-E (+11) | SES: Astra 4A, SES: SES-5 |
| 7.0E Ku (70) | 7.0E Eutelsat 7C | OK | 2: EUTELSAT 7C, EUTELSAT KONNECT | 14: CYP-SAT-KM-7E, EUTELSAT 1-3, EUTELSAT 2-7E (+11) | Eutelsat: Eutelsat 7C |
| 9.0E Ku (90) | 9.0E Ku-band Eutelsat 9B & Ka-Sat 9A | OK | 2: EUTELSAT 9B, EUTELSAT KA-SAT 9A | 20: CHE-SAT-9E, CYP-SAT-KM-9E, EDRS-1 (+17) | Eutelsat: Eutelsat 9B |
| 9.0E Ka (92) | 9.0E Ka-band Eutelsat 9B & Ka-Sat 9A | OK | 2: EUTELSAT 9B, EUTELSAT KA-SAT 9A | 20: CHE-SAT-9E, CYP-SAT-KM-9E, EDRS-1 (+17) | Eutelsat: Eutelsat 9B |
| 10.0E Ku (100) | 10.0E Ku-band Eutelsat 10B | OK | 3: ECHOSTAR 21, EUTELSAT 10B, LUCH-5X (OLYMP-K 2) | 14: 3GSAT-G17R, ECHOSTAR-EML1, EUTELSAT 2-10E (+11) | Eutelsat: Eutelsat 10B |
| 10.0E C (101) | 10.0E C-band Eutelsat 10B | OK | 3: ECHOSTAR 21, EUTELSAT 10B, LUCH-5X (OLYMP-K 2) | 14: 3GSAT-G17R, ECHOSTAR-EML1, EUTELSAT 2-10E (+11) | Eutelsat: Eutelsat 10B |
| 13.0E Ku (130) | 13.0E Hotbird 13F/13G | OK | 3: COMSATBW-2, EUTELSAT HOTBIRD 13F, EUTELSAT HOTBIRD 13G | 16: CYP-SAT-KM-13E, ENSAT-12.8E, EUTELSAT 2-13E (+13) | Eutelsat: Eutelsat Hotbird 13F, Eutelsat: Eutelsat Hotbird 13G |
| 16.0E Ku (160) | 16.0E Ku-band Eutelsat 16D | OK | 1: EUTELSAT 7B | 15: EUTELSAT 2-16E, EUTELSAT 3-16E, EUTELSAT-B1-16E (+12) | Eutelsat: Eutelsat 7B |
| 16.0E Ka (162) | 16.0E Ka-band Eutelsat 16D | OK | 1: EUTELSAT 7B | 15: EUTELSAT 2-16E, EUTELSAT 3-16E, EUTELSAT-B1-16E (+12) | Eutelsat: Eutelsat 7B |
| 17.0E Ku (170) | 17.0E Ku-band Amos 17 | OK | 2: AMOS-17, TIANLIAN 1-05 | 6: AMS-C8-17E, AMS-CK-17E, CTDRS-2-16.8E (+3) | Spacecom (Amos): Amos 17 |
| 17.0E C (171) | 17.0E C-band Amos 17 | OK | 2: AMOS-17, TIANLIAN 1-05 | 6: AMS-C8-17E, AMS-CK-17E, CTDRS-2-16.8E (+3) | Spacecom (Amos): Amos 17 |
| 19.2E Ku (192) | 19.2E Astra 1N/1P | OK | 4: ASTRA 1KR, ASTRA 1M, ASTRA 1N (+1) | 11: APSTAR-G6-18.8E, CHNHTSAT-19.4E, GDL-6 (+8) | SES: Astra 1KR, SES: Astra 1M, SES: Astra 1N, SES: Astra 1P |
| 20.0E C (201) | 20.0E C-band Arabsat 5C | OK | 1: ARABSAT-5C | 7: ARABSAT 2-C, ARABSAT 5C-20E, ARABSAT 7C-20E (+4) | Arabsat: Arabsat 5C |
| 21.5E Ku (215) | 21.5E Eutelsat 21B | OK | 1: EUTELSAT 21B | 15: EP-SAT-21.5E, EP-SAT-22E, EUTELSAT 1-5 (+12) | Eutelsat: Eutelsat 21B |
| 23.5E Ku (235) | 23.5E Astra 3C | OK | 4: ASTRA 3B, ASTRA 5B, MEV-1 (+1) | 18: DFS II-1, DFS-1, ENSAT-23E (+14) | SES: Astra 3B, SES: Astra 3C |
| 25.5E Ku (255) | 25.5E Ku-band Es'hail 1 | OK | 2: ES'HAIL 1, ES'HAIL 2 | 37: ALPHASAT TDP5, ARABSAT 1-B, ARABSAT 2-B (+34) | - |
| 25.5E Ka (257) | 25.5E Ka-band Es'hail 1 | OK | 2: ES'HAIL 1, ES'HAIL 2 | 37: ALPHASAT TDP5, ARABSAT 1-B, ARABSAT 2-B (+34) | - |
| 26.0E Ku (260) | 26.0E Ku-band Badr 7/8 & Es'hail 2 | OK | 3: ARABSAT-7B (BADR-8), BADR-7 (ARABSAT-6B), ES'HAIL 2 | 27: ARABSAT 1-B, ARABSAT 2-B, ARABSAT 5B-26E (+24) | Arabsat: Badr-7, Arabsat: Badr-8 |
| 26.0E C (261) | 26.0E C-band Badr 7/8 & Es'hail 2 | OK | 3: ARABSAT-7B (BADR-8), BADR-7 (ARABSAT-6B), ES'HAIL 2 | 27: ARABSAT 1-B, ARABSAT 2-B, ARABSAT 5B-26E (+24) | Arabsat: Badr-7, Arabsat: Badr-8 |
| 28.2E Ku (282) | 28.2E Astra 2E/2F/2G | OK | 3: ASTRA 2E, ASTRA 2F, ASTRA 2G | 8: DFS II-2, DFS-2, LUX-28.2E (+5) | SES: Astra 2E, SES: Astra 2F, SES: Astra 2G |
| 30.5E Ku (305) | 30.5E Arabsat 5A/6A | OK | 3: ARABSAT-5A, ARABSAT-6A, BADR-5 | 28: ARABSAT 2-A, ARABSAT 5A-30.5E, ARABSAT 7A-30.5E (+25) | Arabsat: Arabsat 5A, Arabsat: Arabsat 6A, Arabsat: Badr-5 |
| 31.0E Ku (310) | 31.0E Türksat 5A | OK | 2: HYLAS 2, TURKSAT 5A | 28: ARABSAT 2-A, ARABSAT 5A-30.5E, ARABSAT 7A-30.5E (+25) | Türksat: Türksat 5A |
| 36.0E Ku (360) | 36.0E Eutelsat 36D & Express AMU1 | OK | 2: EUTELSAT 36D, EXPRESS-AMU1 | 16: CHNSAT-C-36.5E, EGYCOMM0A, EUTELSAT 2-36E (+13) | Eutelsat: Eutelsat 36C, Eutelsat: Eutelsat 36D, RSCC: Express AMU1 |
| 38.2E Ku (382) | 38.2E Ku-band Paksat MM1 | OK | 1: PAKSAT-MM1 | 7: ATHENA-FIDUS-38E, PAKSAT-1, PAKSAT-1R (+4) | - |
| 38.2E C (383) | 38.2E C-band Paksat MM1 | OK | 1: PAKSAT-MM1 | 7: ATHENA-FIDUS-38E, PAKSAT-1, PAKSAT-1R (+4) | - |
| 39.0E Ku (390) | 39.0E Hellas Sat 3/4 | OK | 2: HELLAS-SAT 3, HELLAS-SAT 4 & SGS-1 | 11: DJCF-1A, HELLAS-SAT, HELLAS-SAT-2G (+8) | Hellas Sat: Hellas Sat 3, Hellas Sat: Hellas Sat 4 |
| 40.0E Ku (400) | 40.0E Ku-band Express AM7 | OK | 1: EXPRESS-AM7 | 12: CHNNEWSAT-G1-40E, DJCF-1A, EXPRESS-4 (+8) | RSCC: Express AM7 |
| 40.0E C (401) | 40.0E C-band Express AM7 | OK | 1: EXPRESS-AM7 | 12: CHNNEWSAT-G1-40E, DJCF-1A, EXPRESS-4 (+8) | RSCC: Express AM7 |
| 42.0E Ku (420) | 42.0E Ku-band Türksat 3A/4A/5B/6A | OK | 4: TURKSAT 3A, TURKSAT 4A, TURKSAT 5B (+1) | 18: CHNSAT-C-42.2E, IDRSS-ISL-42.5E, IDRSS-NPB-42.5E (+15) | Türksat: Türksat 3A, Türksat: Türksat 4A, Türksat: Türksat 5B, Türksat: Türksat 6A |
| 42.0E Ka (422) | 42.0E Ka-band Türksat 3A/4A/5B/6A | OK | 4: TURKSAT 3A, TURKSAT 4A, TURKSAT 5B (+1) | 18: CHNSAT-C-42.2E, IDRSS-ISL-42.5E, IDRSS-NPB-42.5E (+15) | Türksat: Türksat 3A, Türksat: Türksat 4A, Türksat: Türksat 5B, Türksat: Türksat 6A |
| 42.5E Ku (425) | 42.5E Ku-band NigComSat 1R | OK | 1: NIGCOMSAT 1R | 17: CHNSAT-C-42.2E, IDRSS-ISL-42.5E, IDRSS-NPB-42.5E (+14) | - |
| 42.5E C (426) | 42.5E C-band NigComSat 1R | OK | 1: NIGCOMSAT 1R | 17: CHNSAT-C-42.2E, IDRSS-ISL-42.5E, IDRSS-NPB-42.5E (+14) | - |
| 45.1E Ku (451) | 45.1E Azerspace 2/Intelsat 38 | OK | 2: AZERSPACE 2 (IS-38), COSMOS 2520 | 18: AZERSAT-J (45E), BV-SAT-45E, EUROPE*STAR-1 (+15) | - |
| 46.0E Ku (460) | 46.0E Ku-band Azerspace 1 | OK | 1: AZERSPACE 1 | 13: AZERSAT-46E, AZERSAT-46E-A, AZERSAT-46E-K (+10) | - |
| 46.0E C (461) | 46.0E C-band Azerspace 1 | OK | 1: AZERSPACE 1 | 13: AZERSAT-46E, AZERSAT-46E-A, AZERSAT-46E-K (+10) | - |
| 49.0E C (491) | 49.0E C-band Yamal 601 | OK | 1: YAMAL 601 | 10: CHNSAT-B-49.5E, GALS-13, ROSCOM-4 (+7) | Gazprom Space Systems: Yamal 601 |
| 50.0E Ku (500) | 50.0E Türksat 4B | OK | 1: TURKSAT 4B | 13: CHNSAT-B-49.5E, SECOMSAT-3-50E, THAICOM-C1 (+10) | Türksat: Türksat 4B |
| 51.5E Ku (515) | 51.5E Ku-band Belintersat 1 | OK | 1: BELINTERSAT-1 | 14: CHINASAT-51.5E, CHINASAT-CL2, CHINASAT-H-51.5E (+11) | - |
| 51.5E C (516) | 51.5E C-band Belintersat 1 | OK | 1: BELINTERSAT-1 | 14: CHINASAT-51.5E, CHINASAT-CL2, CHINASAT-H-51.5E (+11) | - |
| 52.0E Ku (520) | 52.0E TurkmenÄlem/MonacoSat | OK | 1: TURKMENALEM52E/MONACOSAT | 17: CHINASAT-51.5E, CHINASAT-CL2, CHINASAT-H-51.5E (+14) | - |
| 52.5E Ku (525) | 52.5E Al Yah 1 | OK | 2: SKYNET 5D, YAHSAT 1A | 19: EMARSAT-1G, EMARSAT-5G, EXPRESS-5 (+16) | Yahsat: Al Yah 1 |
| 53.0E Ku (530) | 53.0E Express AM6 | OK | 1: EUTELSAT 53A | 17: EMARSAT-1G, EMARSAT-5G, EXPRESS-5 (+14) | Eutelsat: Eutelsat 53A |
| 54.9E Ku (549) | 54.9E G-Sat 16 & Yamal 402 | OK | 3: GSAT-16, GSAT-29, YAMAL 402 | 25: INSAT-2(55), INSAT-2T (55), INSAT-EHFL-55E (+22) | Gazprom Space Systems: Yamal 402 |
| 56.0E Ku (560) | 56.0E Express AT2 | OK | 1: EXPRESS-AT2 | 7: IRANSAT-B-56E, MADAR-56E, PAKSAT-MM1-56.5E (+4) | RSCC: Express AT2 |
| 57.0E Ku (570) | 57.0E Ku-band NSS 12 | OK | 1: NSS-12 | 16: INTELSAT5A INDOC2, INTELSAT7 57E, INTELSAT8 57E (+13) | SES: NSS-12 |
| 57.0E C (571) | 57.0E C-band NSS 12 | OK | 1: NSS-12 | 16: INTELSAT5A INDOC2, INTELSAT7 57E, INTELSAT8 57E (+13) | SES: NSS-12 |
| 58.5E Ku (585) | 58.5E KazSat 3 | OK | 1: KAZSAT-3 | 13: ARABSAT-10Q-58.5E, COMPASS-58.75E, COMPASS-A-58.75E (+10) | - |
| 62.0E Ku (620) | 62.0E Ku-band Intelsat 39 | OK | 1: INTELSAT 39 (IS-39) | 13: CHNSAT-B-62.4E, IK-61.5E, INTELSAT6 62E (+10) | Intelsat (part of SES since 2025): Intelsat 39 |
| 62.0E C (621) | 62.0E C-band Intelsat 39 | OK | 1: INTELSAT 39 (IS-39) | 13: CHNSAT-B-62.4E, IK-61.5E, INTELSAT6 62E (+10) | Intelsat (part of SES since 2025): Intelsat 39 |
| 65.0E Ku (650) | 65.0E Amos 4 | OK | 1: AMOS-4 | 1: AMS-4-65E | Spacecom (Amos): Amos 4 |
| 66.0E Ku (660) | 66.0E Ku-band Intelsat 17 | OK | 1: INTELSAT 17 (IS-17) | 10: DFH-5-03A, INTELSAT7 66E, INTELSAT9 66E (+7) | Intelsat (part of SES since 2025): Intelsat 17 |
| 66.0E C (661) | 66.0E C-band Intelsat 17 | OK | 1: INTELSAT 17 (IS-17) | 10: DFH-5-03A, INTELSAT7 66E, INTELSAT9 66E (+7) | Intelsat (part of SES since 2025): Intelsat 17 |
| 68.5E Ku (685) | 68.5E Ku-band Intelsat 20/36 | OK | 1: INTELSAT 20 (IS-20) | 13: CHNNEWSAT-G1-68E, DEF-R-SAT-5B, GALS-14 (+10) | Intelsat (part of SES since 2025): Intelsat 20, Intelsat (part of SES since 2025): Intelsat 36 (uncertain) |
| 68.5E C (686) | 68.5E C-band Intelsat 20/36 | OK | 1: INTELSAT 20 (IS-20) | 13: CHNNEWSAT-G1-68E, DEF-R-SAT-5B, GALS-14 (+10) | Intelsat (part of SES since 2025): Intelsat 20, Intelsat (part of SES since 2025): Intelsat 36 (uncertain) |
| 70.5E Ku (705) | 70.5E Eutelsat 70B | OK | 1: EUTELSAT 70B | 23: BV-SAT-70E, CYP-SAT-KM-70.5E, EUTELSAT 3-70.5E (+20) | Eutelsat: Eutelsat 70B |
| 72.1E C (722) | 72.1E C-band Intelsat 22 | OK | 1: INTELSAT 22 (IS-22) | 24: ADF UHF-2, AMS-C13-72E, CNSAT-72E (+21) | Intelsat (part of SES since 2025): Intelsat 22 |
| 75.0E Ku (750) | 75.0E Ku-band ABS 2/2A | OK | 2: ABS-2, ABS-2A (MONGOLSAT-1) | 14: CHNSAT-C-75.5E, FLTSATCOM-C INDOC-3, IK-74.5E (+11) | ABS: ABS-2, ABS: ABS-2A |
| 75.0E C (751) | 75.0E C-band ABS 2/2A | OK | 2: ABS-2, ABS-2A (MONGOLSAT-1) | 14: CHNSAT-C-75.5E, FLTSATCOM-C INDOC-3, IK-74.5E (+11) | ABS: ABS-2, ABS: ABS-2A |
| 76.5E Ku (765) | 76.5E Ku-band Apstar 7 | OK | 1: APSTAR-7 | 12: APSTAR-4, APSTAR-76E, APSTAR-76E-R (+9) | - |
| 76.5E C (766) | 76.5E C-band Apstar 7 | OK | 1: APSTAR-7 | 12: APSTAR-4, APSTAR-76E, APSTAR-76E-R (+9) | - |
| 78.5E Ku (785) | 78.5E Ku-band Thaicom 6/8 | OK | 2: THAICOM 6, THAICOM 8 | 23: AMS-C11-78E, CHNNEWSAT-G1-78.2E, FYGEOSAT-A-79E (+20) | Thaicom (Gulf Space Technology since 2026): Thaicom 6, Thaicom (Gulf Space Technology since 2026): Thaicom 8 |
| 78.5E C (786) | 78.5E C-band Thaicom 6/8 | OK | 2: THAICOM 6, THAICOM 8 | 23: AMS-C11-78E, CHNNEWSAT-G1-78.2E, FYGEOSAT-A-79E (+20) | Thaicom (Gulf Space Technology since 2026): Thaicom 6, Thaicom (Gulf Space Technology since 2026): Thaicom 8 |
| 80.0E Ku (800) | 80.0E Express 80 | OK | 3: BEIDOU-3 G2, COSMOS 2513, EXPRESS 80 | 17: CHINASAT-31, CHINASAT-34A, COMPASS-80.3E (+14) | RSCC: Express 80 |
| 83.0E Ku (830) | 83.0E Ku-band G-Sat 10/24/30 | OK | 4: CMS-01, CMS-02 (GSAT-24), GSAT-10 (+1) | 17: F-SAT-N7-83.5E, INMARSAT-6-83E5, INMARSAT-ISL-83.5E (+14) | - |
| 83.0E C (831) | 83.0E C-band G-Sat 10/24/30 | OK | 4: CMS-01, CMS-02 (GSAT-24), GSAT-10 (+1) | 17: F-SAT-N7-83.5E, INMARSAT-6-83E5, INMARSAT-ISL-83.5E (+14) | - |
| 87.5E C (876) | 87.5E C-band ChinaSat 12 | OK | 1: ZHONGXING-12 | 27: ADF 88E IOR, ADF WEST-2, AMS-C12-87E (+24) | - |
| 88.0E Ku (880) | 88.0E Ku-band ST 2 | OK | 1: ST-2 | 21: ADF 88E IOR, ADF WEST-2, ASIASAT-88.2Q (+18) | - |
| 88.0E C (881) | 88.0E C-band ST 2 | OK | 1: ST-2 | 21: ADF 88E IOR, ADF WEST-2, ASIASAT-88.2Q (+18) | - |
| 90.0E Ku (900) | 90.0E Ku-band Yamal 401 | OK | 1: YAMAL 401 | 21: CHNHTSAT-90.3E, CNSAT-89.8E, EXPRESS-7 (+18) | Gazprom Space Systems: Yamal 401 |
| 90.0E C (901) | 90.0E C-band Yamal 401 | OK | 1: YAMAL 401 | 21: CHNHTSAT-90.3E, CNSAT-89.8E, EXPRESS-7 (+18) | Gazprom Space Systems: Yamal 401 |
| 91.5E Ku (915) | 91.5E Ku-band Measat 3b/3d | OK | 2: MEASAT 3D, MEASAT-3B | 17: MEASAT-1, MEASAT-1A, MEASAT-1B (+14) | Measat: Measat 3b, Measat: Measat 3d |
| 91.5E C (916) | 91.5E C-band Measat 3b/3d | OK | 2: MEASAT 3D, MEASAT-3B | 17: MEASAT-1, MEASAT-1A, MEASAT-1B (+14) | Measat: Measat 3b, Measat: Measat 3d |
| 93.5E Ku (935) | 93.5E Ku-band G-Sat 15/17 | OK | 2: GSAT-15, GSAT-17 | 27: DEF-R-SAT-3A, IND-SATS-93.5E, INSAT-2(93.5) (+24) | - |
| 93.5E C (936) | 93.5E C-band G-Sat 15/17 | OK | 2: GSAT-15, GSAT-17 | 27: DEF-R-SAT-3A, IND-SATS-93.5E, INSAT-2(93.5) (+24) | - |
| 95.0E Ku (950) | 95.0E SES 8/12 | OK | 2: SES-12, SES-8 | 18: ADF 95E IOR, CSDRN, CSDRN-5M (+15) | SES: SES-12, SES: SES-8 |
| 96.5E C (966) | 96.5E C-band Express 103 | OK | 1: EXPRESS 103 | 15: CBGSAT-96.1E, EXPRESS-8, EXPRESS-8B (+12) | RSCC: Express 103 |
| 97.3E Ku (973) | 97.3E G-Sat 9 | OK | 1: GSAT-9 | 5: INSAT-C-Y17(97.3E), KOREASAT-97A, MADAR-97E (+2) | - |
| 98.0E C (981) | 98.0E C-band ChinaSat 11 | OK | 3: ZHONGXING-11, ZHONGXING-2A, ZHONGXING-2E | 14: CHINASAT-22, CHINASAT-3, CHINASAT-44 (+11) | - |
| 100.5E Ku (1005) | 100.5E Ku-band AsiaSat 5 | OK | 1: ASIASAT 5 | 10: ASIASAT-100.5P, ASIASAT-E, ASIASAT-EK1 (+7) | AsiaSat: AsiaSat 5 |
| 100.5E C (1006) | 100.5E C-band AsiaSat 5 | OK | 1: ASIASAT 5 | 10: ASIASAT-100.5P, ASIASAT-E, ASIASAT-EK1 (+7) | AsiaSat: AsiaSat 5 |
| 103.0E Ku (1030) | 103.0E Ku-band Express AMU3 | OK | 1: EXPRESS AMU-3 | 18: CHINASAT-65, CHNSAT-103E, CHNSAT-B-103E (+15) | RSCC: Express AMU3 |
| 103.0E C (1031) | 103.0E C-band Express AMU3 | OK | 1: EXPRESS AMU-3 | 18: CHINASAT-65, CHNSAT-103E, CHNSAT-B-103E (+15) | RSCC: Express AMU3 |
| 105.5E Ku (1055) | 105.5E Ku-band AsiaSat 7 | OK | 3: ASIASAT 7, ASIASAT 8 (AMOS-7), GAOFEN-4 | 19: ASIABSS, ASIASAT-1, ASIASAT-105.5P (+16) | AsiaSat: AsiaSat 7, AsiaSat: AsiaSat 8 |
| 105.5E C (1056) | 105.5E C-band AsiaSat 7 | OK | 3: ASIASAT 7, ASIASAT 8 (AMOS-7), GAOFEN-4 | 19: ASIABSS, ASIASAT-1, ASIASAT-105.5P (+16) | AsiaSat: AsiaSat 7, AsiaSat: AsiaSat 8 |
| 108.1E Ku (1081) | 108.1E Ku-band SES 7/9 & Merah Putih | OK | 3: SES-7 (PROTOSTAR 2), SES-9, TELKOM 4 (MERAH PUTIH) | 16: AM-SAT A4, AM-SAT-108.2E-G, GIBSAT-108.2E (+13) | SES: SES-7, SES: SES-9 |
| 108.1E C (1082) | 108.1E C-band SES 7/9 & Merah Putih | OK | 3: SES-7 (PROTOSTAR 2), SES-9, TELKOM 4 (MERAH PUTIH) | 16: AM-SAT A4, AM-SAT-108.2E-G, GIBSAT-108.2E (+13) | SES: SES-7, SES: SES-9 |
| 113.0E Ku (1130) | 113.0E Koreasat 5A | OK | 3: KOREASAT 5A, MERAH PUTIH 2, NUSANTARA LIMA (NUSANTARA 5) | 16: CHINASAT-E-113E, CHINASAT-H-113E, CHNSAT-C-112.5E (+13) | - |
| 115.5E C (1156) | 115.5E C-band ChinaSat 6E | OK | 1: ZHONGXING-6E | 16: CHINASAT-115.5E, CHINASAT-D-115.5E, CHINASAT-DL5 (+13) | - |
| 116.0E Ku (1160) | 116.0E Koreasat 6A/7 | OK | 3: KOREASAT 116, KOREASAT 6A, KOREASAT 7 | 23: CHINASAT-115.5E, CHINASAT-D-115.5E, CHINASAT-DL5 (+20) | - |
| 118.0E Ku (1180) | 118.0E Telkom 3S | OK | 2: TELKOM 3S, ZHONGXING-4A | 13: CHNNEWSAT-G1-118E, CHNNEWSAT-G2-118E, CHNSAT-118E (+10) | - |
| 119.1E Ku (1191) | 119.1E Ku-band Bangladesh 1 | OK | 1: BANGABANDHUSAT-1 | 8: IOMSAT-119.5E, MEASAT-119.5E-20, MEASAT-119.5E-23 (+5) | - |
| 119.1E C (1192) | 119.1E C-band Bangladesh 1 | OK | 1: BANGABANDHUSAT-1 | 8: IOMSAT-119.5E, MEASAT-119.5E-20, MEASAT-119.5E-23 (+5) | - |
| 120.0E C (1201) | 120.0E C-band AsiaSat 6/Thaicom 7 | OK | 1: ASIASAT 6 | 15: ASIASAT-120P, ASIASAT-120V, DFH-5-04B (+12) | AsiaSat: AsiaSat 6 |
| 122.0E Ku (1220) | 122.0E Ku-band AsiaSat 9 | OK | 1: ASIASAT 9 | 11: ASIASAT-122T, ASIASAT-A, ASIASAT-AAA (+8) | AsiaSat: AsiaSat 9 |
| 122.0E C (1221) | 122.0E C-band AsiaSat 9 | OK | 1: ASIASAT 9 | 11: ASIASAT-122T, ASIASAT-A, ASIASAT-AAA (+8) | AsiaSat: AsiaSat 9 |
| 124.0E Ku (1240) | 124.0E JCSAT 4B | OK | 1: JCSAT-13 | 14: F-SAT-N8-123.5E, FY-2C, FY-2CS (+11) | - |
| 125.0E C (1251) | 125.0E C-band ChinaSat 6D | OK | 3: TIANTONG-1 2, ZHONGXING-26, ZHONGXING-6D | 14: CHINASAT-49, CHINASAT-D-125E, CHINASAT-DL6 (+11) | - |
| 128.0E Ku (1280) | 128.0E JCSAT 3A | OK | 5: COSMOS 2526, COSMOS 2589, GEO-KOMPSAT-2A (+2) | 25: BV-SAT-128E, COMS-128.2E, GALS-10 (+22) | - |
| 128.5E Ku (1285) | 128.5E Ku-band LaoSat 1 | OK | 3: GEO-KOMPSAT-2A, GEO-KOMPSAT-2B, LAOSAT 1 | 25: BV-SAT-128E, COMS-128.2E, GALS-10 (+22) | - |
| 128.5E C (1286) | 128.5E C-band LaoSat 1 | OK | 3: GEO-KOMPSAT-2A, GEO-KOMPSAT-2B, LAOSAT 1 | 25: BV-SAT-128E, COMS-128.2E, GALS-10 (+22) | - |
| 131.9E Ku (1319) | 131.9E Vinasat 1/2 | OK | 4: JCSAT-12 (JCSAT-RA), JCSAT-5A, VINASAT-1 (+1) | 21: D-STAR-1, F-SAT-N7-132E, IOMSAT-132E (+18) | - |
| 134.0E Ku (1340) | 134.0E Ku-band Apstar 6C | OK | 4: APSTAR-6C, APSTAR-6D, APSTAR-6E (+1) | 12: APSTAR-2, CHINASAT-134E, CHNBSAT-K-134E (+9) | - |
| 134.0E C (1341) | 134.0E C-band Apstar 6C | OK | 4: APSTAR-6C, APSTAR-6D, APSTAR-6E (+1) | 12: APSTAR-2, CHINASAT-134E, CHNBSAT-K-134E (+9) | - |
| 138.0E Ku (1380) | 138.0E Ku-band Telstar 18 Vantage | OK | 1: TELSTAR 18V | 11: APSTAR-5-KU, CHINASAT-138E, G4SAT-138E (+8) | Telesat: Telstar 18 Vantage |
| 138.0E C (1381) | 138.0E C-band Telstar 18 Vantage | OK | 1: TELSTAR 18V | 11: APSTAR-5-KU, CHINASAT-138E, G4SAT-138E (+8) | Telesat: Telstar 18 Vantage |
| 140.0E Ku (1400) | 140.0E Express AM5 | OK | 3: BEIDOU-3 G4, EXPRESS-AM5, SKY MUSTER 1 (NBN1A) | 13: ADF 140E POR, APSTAR-G5-140.5E, AUS-NBN-3 (+10) | RSCC: Express AM5 |
| 144.0E Ku (1440) | 144.0E JCSAT 144C | OK | 2: DSN-3 (KIRAMEKI-3), JCSAT-16 | 22: CHINASAT-35C, COMPASS-A-144.5E, COMPASS-B-144.5E (+19) | - |
| 145.0E C (1451) | 145.0E C-band Express AMU7 | OK | 2: EXPRESS AMU-7, SKY MUSTER 2 (NBN1B) | 13: AUS-NBN-4, CANGYU-1, CHINASAT-35C (+9) | RSCC: Express AMU7 |
| 146.0E C (1461) | 146.0E C-band Nusantara Satu | OK | 2: NUSANTARA SATU, NUSANTARA TIGA (SATRIA) | 8: KOMINFO-1, NUSANTARA-PE1-A, NUSANTARA-TG1-A (+5) | - |
| 150.5E C (1506) | 150.5E C-band BRIsat | OK | 1: BRISAT | 15: JCSAT-1, JCSAT-1R, JCSAT-FO-150E (+12) | - |
| 154.0E Ku (1540) | 154.0E JCSAT 2B | OK | 1: JCSAT-2B | 9: IOMSAT-R1, JCSAT-2, JCSAT-2R (+6) | - |
| 154.0E C (1541) | 154.0E C-band JCSAT 2B | OK | 1: JCSAT-2B | 9: IOMSAT-R1, JCSAT-2, JCSAT-2R (+6) | - |
| 156.0E Ku (1560) | 156.0E Optus 10 | OK | 2: OPTUS 10, OPTUS D3 | 14: ADF 156E GOV, ADF 156E POR, AUSSAT B 156E S (+11) | - |
| 159.0E C (1591) | 159.0E C-band ABS 6 | OK | 1: ABS-6 | 9: F-SAT-N7-159.5E, PACIFISAT C/KU-2, PACIFISAT KA-2 159E (+6) | ABS: ABS-6 |
| 160.0E Ku (1600) | 160.0E Measat 3a & Koreasat 6 | OK | 3: BEIDOU-3 G1, KOREASAT 6, MEASAT-3A | 12: AUSSAT B 160E, AUSSAT B 160E NZ, AUSSAT B 160E S (+9) | Measat: Measat 3a |
| 162.0E Ku (1620) | 162.0E Superbird B3 | OK | 1: SUPERBIRD-B3 | 15: CHNSAT-B-161.6E, JMCS-162E, JMCS-3B (+12) | - |
| 166.0E Ku (1660) | 166.0E Ku-band Intelsat 19 | OK | 2: ELEKTRO-L 4, INTELSAT 19 (IS-19) | 10: DIMENSION-4, GALS-M-6, GOMS-166E (+7) | Intelsat (part of SES since 2025): Intelsat 19 |
| 166.0E C (1661) | 166.0E C-band Intelsat 19 | OK | 2: ELEKTRO-L 4, INTELSAT 19 (IS-19) | 10: DIMENSION-4, GALS-M-6, GOMS-166E (+7) | Intelsat (part of SES since 2025): Intelsat 19 |
| 169.0E C (1691) | 169.0E C-band Horizons 3e | OK | 2: CHINASAT 3B, HORIZONS-3E | 10: CHNNEWSAT-G1-169E, CHNNEWSAT-G2-169E, F-SAT-N7-169E (+7) | Intelsat (part of SES since 2025): Horizons 3e |
| 172.0E Ku (1720) | 172.0E Ku-band Eutelsat 172B | OK | 1: EUTELSAT 172B | 10: F-SAT-N-172E, F-SAT-N7-172E, FLTSATCOM W PAC (+7) | Eutelsat: Eutelsat 172B |
| 172.0E C (1721) | 172.0E C-band Eutelsat 172B | OK | 1: EUTELSAT 172B | 10: F-SAT-N-172E, F-SAT-N7-172E, FLTSATCOM W PAC (+7) | Eutelsat: Eutelsat 172B |
| 180.0E Ku (1800) | 180.0E Ku-band Intelsat 18 | OK | 1: INTELSAT 18 (IS-18) | 12: CHNSAT-B-179.6E, INMARSAT-KA 180E, INTELSAT5 PAC3 (+9) | Intelsat (part of SES since 2025): Intelsat 18 |
| 180.0E C (1801) | 180.0E C-band Intelsat 18 | OK | 1: INTELSAT 18 (IS-18) | 12: CHNSAT-B-179.6E, INMARSAT-KA 180E, INTELSAT5 PAC3 (+9) | Intelsat (part of SES since 2025): Intelsat 18 |

## Name suggestions

The active satellites at these positions (operator lists and CelesTrak objects) do not match the name in satellites.xml. A suggestion only: names are never changed automatically; a maintainer decides (names come from the previous output, docs/maintainers/).

| Position | In satellites.xml | Suggested | Active objects |
|---|---|---|---|
| 37.5W C (-376) | 37.5W C-band NSS 10 | 37.5W C-band Telstar 11N | TELSTAR 11N |
| 24.5W Ku (-245) | 24.5W Alcomsat 1 | 24.5W Astra 1L | ASTRA 1L |
| 16.0E Ku (160) | 16.0E Ku-band Eutelsat 16D | 16.0E Eutelsat 7B | EUTELSAT 7B |
| 16.0E Ka (162) | 16.0E Ka-band Eutelsat 16D | 16.0E Ka-band Eutelsat 7B | EUTELSAT 7B |
| 53.0E Ku (530) | 53.0E Express AM6 | 53.0E Eutelsat 53A | EUTELSAT 53A |
| 124.0E Ku (1240) | 124.0E JCSAT 4B | 124.0E JCSAT-13 | JCSAT-13 |
| 144.0E Ku (1440) | 144.0E JCSAT 144C | 144.0E DSN-3/JCSAT-16 | DSN-3 (KIRAMEKI-3), JCSAT-16 |

## Active objects of TV operators without a position in satellites.xml

Information only: an object here may carry no TV, be a spare, or be moving to another position.

| Longitude | Object | NORAD | Operator |
|---|---|---|---|
| 150.0W | GALAXY 13 (HORIZONS-1) | 27954 | Intelsat (part of SES since 2025) |
| 129.2W | SES-15 | 42709 | SES |
| 129.0W | GALAXY 34 (G-34) | 54027 | Intelsat (part of SES since 2025) |
| 118.7W | ANIK F3 | 31102 | Telesat |
| 95.1W | INTELSAT 31 (IS-31) | 41581 | Intelsat (part of SES since 2025) |
| 95.1W | INTELSAT 30 (IS-30) | 40271 | Intelsat (part of SES since 2025) |
| 82.0W | NIMIQ 4 | 33373 | Telesat |
| 36.1W | HISPASAT 36W-1 | 41942 | Hispasat |
| 31.7W | INTELSAT 28 (IS-28) | 37392 | Intelsat (part of SES since 2025) |
| 20.3W | AL YAH 3 | 43174 | Yahsat |
| 7.4W | EUTELSAT 7 WEST A | 37816 | Eutelsat |
| 2.6E | EUTELSAT KONNECT VHTS | 53765 | Eutelsat |
| 33.1E | EUTELSAT 33F | 29270 | Eutelsat |
| 34.4E | BADR-4 | 29526 | Arabsat |
| 47.6E | YAHSAT 1B | 38245 | Yahsat |
| 47.7E | EUTELSAT QUANTUM | 49056 | Eutelsat |
| 50.5E | EUTELSAT 36B | 36101 | Eutelsat |
| 78.0E | AMOS-3 | 32794 | Spacecom (Amos) |
| 85.1E | INTELSAT 15 (IS-15) | 36106 | Intelsat (part of SES since 2025) |
| 85.1E | INTELSAT 16 (IS-16) | 36397 | Intelsat (part of SES since 2025) |
| 89.4E | EXPRESS-AT1 | 39612 | RSCC |
| 176.0E | NSS-11 | 26554 | SES |
