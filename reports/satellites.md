# Satellite (satellites.xml)

Made 2026-12-27 22:24 UTC from main [c08162d3](https://github.com/kevinrossnl/dvb-tuning/commit/c08162d3e11eed556eeca48489ac97d74afa70f2), run [52180319783](https://github.com/kevinrossnl/dvb-tuning/actions/runs/52180319783).

How satellites.xml was made in this run: its sources, the checks and what the numbers mean.

[The list](../formats/enigma2/satellites.xml) · [what changed](../CHANGES.md) · [every position](README.md#satellite)

| What | Now |
|---|---|
| Positions | 211 |
| Lines | 3354 |
| Last change | 2026-12-27: 16 lines new, 4 lines changed |
| Lines that wait to be removed | 6 |
| Sources disagree, rows on the pages | 240 |
| Not in the list, rows on the pages | 4321 |
| Waiting, rows on the pages | 6 |
| To check, rows on the pages | 208 |

Satellites (satellites.xml): sources kingofsat, lyngsat, receiver-si, sat-si, settings-openpli-community, receiver scans (3). Transponders: 6450, in the output: 3348, with disagreements: 140.

Position gate: on (410 active geostationary objects, 2696 ITU filings): no new position held back.

## Positions to review (0)

New positions (not in the previous output) without an active geostationary object or ITU filing nearby are not in satellites.xml. A maintainer checks them and approves a real one in curated/satellites/positions-allowlist.json (docs/maintainers/).

None.

## Per source

Every line a source gives counts here, also the ones that are not in the list. The page about the quality per source counts only the lines in the list, so its numbers are lower.

| Source | Transponders | Only in this source | In the minority on a field |
|---|---|---|---|
| kingofsat | 4288 | 3066 | 134 |
| lyngsat | 3301 | 2078 | 37 |
| receiver scans | 233 | 0 | 0 |
| receiver-si | 210 | 0 | 1 |
| sat-si | 232 | 0 | 1 |
| settings-openpli-community | 827 | 28 | 70 |

## Positions aligned (4)

Positions of a source that were moved to the position the other sources use.

| Source | Position | Aligned to |
|---|---|---|
| settings-openpli-community | 24.8W Ku (-248) | 24.5W Ku (-245) |
| settings-openpli-community | 21.6E Ku (216) | 21.5E Ku (215) |
| settings-openpli-community | 45.0E Ku (450) | 45.1E Ku (451) |
| settings-openpli-community | 55.0E Ku (550) | 54.9E Ku (549) |

## Satellite names that differ (39)

<details>
<summary>Show the 39 rows</summary>

| Position | kingofsat | lyngsat | receiver-si | sat-si | settings-openpli-community | receiver scans (3) |
|---|---|---|---|---|---|---|
| 34.5W Ku (-345) | 34.5W Ku-band Intelsat 35e | 34.5W Ku-band Intelsat 35e |  |  | 34.5W (settings-openpli-community) |  |
| 30.0W Ku (-300) | 30.0W Hispasat 30W-5/30W-6 | 30.0W Hispasat 30W-5/30W-6 |  |  | 30.0W (settings-openpli-community) |  |
| 24.5W Ku (-245) | 24.5W Alcomsat 1 | 24.5W Alcomsat 1 |  |  | 24.8W (settings-openpli-community) |  |
| 22.0W Ku (-220) | 22.0W Ku-band SES 4 | 22.0W Ku-band SES 4 |  |  | 22.0W (settings-openpli-community) |  |
| 15.0W Ku (-150) | 15.0W Telstar 12 Vantage | 15.0W Telstar 12 Vantage |  |  | 15.0W (settings-openpli-community) |  |
| 14.0W Ku (-140) | 14.0W Ku-band Express AM8 | 14.0W Ku-band Express AM8 |  |  | 14.0W (settings-openpli-community) |  |
| 8.0W Ku (-80) | 8.0W Ku-band Eutelsat 8 West B | 8.0W Ku-band Eutelsat 8 West B |  |  | 8.0W (settings-openpli-community) |  |
| 7.0W Ku (-70) | 7.0W Ku-band Nilesat 201/301 &amp; Eutelsat 7 West A | 7.0W Ku-band Nilesat 201/301 &amp; Eutelsat 7 West A |  |  | 7.0W (settings-openpli-community) |  |
| 5.0W Ku (-50) | 5.0W Eutelsat 5 West B | 5.0W Eutelsat 5 West B |  |  | 5.0W (settings-openpli-community) |  |
| 0.8W Ku (-8) | 0.8W Ku-band Thor 5/6/7 &amp; Intelsat 10-02 | 0.8W Ku-band Thor 5/6/7 &amp; Intelsat 10-02 |  |  | 0.8W (settings-openpli-community) |  |
| 1.9E Ku (19) | 1.9E BulgariaSat 1 | 1.9E BulgariaSat 1 |  |  | 1.9E (settings-openpli-community) |  |
| 3.0E Ku (30) | 3.0E Ku-band Eutelsat 3B &amp; Rascom QAF 1R | 3.0E Ku-band Eutelsat 3B &amp; Rascom QAF 1R |  |  | 3.0E (settings-openpli-community) |  |
| 4.8E Ku (48) | 4.8E Ku-band Astra 4A &amp; SES 5 | 4.8E Ku-band Astra 4A &amp; SES 5 |  |  | 4.8E (settings-openpli-community) |  |
| 7.0E Ku (70) | 7.0E Eutelsat 7C | 7.0E Eutelsat 7C |  |  | 7.0E (settings-openpli-community) |  |
| 9.0E Ku (90) | 9.0E Ku-band Eutelsat 9B &amp; Ka-Sat 9A | 9.0E Ku-band Eutelsat 9B &amp; Ka-Sat 9A |  | Ku-band Eutelsat 9B &amp; Ka-Sat 9A | 9.0E (settings-openpli-community) |  |
| 10.0E Ku (100) | 10.0E Ku-band Eutelsat 10B | 10.0E Ku-band Eutelsat 10B |  |  | 10.0E (settings-openpli-community) |  |
| 13.0E Ku (130) | 13.0E Hotbird 13F/13G | 13.0E Hotbird 13F/13G |  | Hotbird 13F/13G | 13.0E (settings-openpli-community) |  |
| 16.0E Ku (160) | 16.0E Ku-band Eutelsat 16D | 16.0E Ku-band Eutelsat 16D |  |  | 16.0E (settings-openpli-community) |  |
| 19.2E Ku (192) | 19.2E Astra 1N/1P | 19.2E Astra 1N/1P |  | Astra 1N/1P | 19.2E (settings-openpli-community) |  |
| 21.5E Ku (215) | 21.5E Eutelsat 21B | 21.5E Eutelsat 21B |  |  | 21.6E (settings-openpli-community) |  |
| 23.5E Ku (235) | 23.5E Astra 3C | 23.5E Astra 3C |  | Astra 3C | 23.5E (settings-openpli-community) |  |
| 25.5E Ku (255) | 25.5E Ku-band Es'hail 1 | 25.5E Ku-band Es'hail 1 |  |  | 25.5E (settings-openpli-community) |  |
| 26.0E Ku (260) | 26.0E Ku-band Badr 7/8 &amp; Es'hail 2 | 26.0E Ku-band Badr 7/8 &amp; Es'hail 2 |  |  | 26.0E (settings-openpli-community) |  |
| 28.2E Ku (282) | 28.2E Astra 2E/2F/2G | 28.2E Astra 2E/2F/2G |  | Astra 2E/2F/2G | 28.2E (settings-openpli-community) |  |
| 31.0E Ku (310) | 31.0E Türksat 5A | 31.0E Türksat 5A |  |  | 31.0E (settings-openpli-community) |  |
| 36.0E Ku (360) | 36.0E Eutelsat 36D &amp; Express AMU1 | 36.0E Eutelsat 36D &amp; Express AMU1 |  |  | 36.0E (settings-openpli-community) |  |
| 42.0E Ku (420) | 42.0E Ku-band Türksat 3A/4A/5B/6A | 42.0E Ku-band Türksat 3A/4A/5B/6A |  |  | 42.0E (settings-openpli-community) |  |
| 45.1E Ku (451) | 45.1E Azerspace 2/Intelsat 38 | 45.1E Azerspace 2/Intelsat 38 |  |  | 45.0E (settings-openpli-community) |  |
| 46.0E Ku (460) | 46.0E Ku-band Azerspace 1 | 46.0E Ku-band Azerspace 1 |  |  | 46.0E (settings-openpli-community) |  |
| 51.5E Ku (515) | 51.5E Ku-band Belintersat 1 | 51.5E Ku-band Belintersat 1 |  |  | 51.5E (settings-openpli-community) |  |
| 52.0E Ku (520) | 52.0E TurkmenÄlem/MonacoSat | 52.0E TurkmenÄlem/MonacoSat |  |  | 52.0E (settings-openpli-community) |  |
| 52.5E Ku (525) | 52.5E Al Yah 1 | 52.5E Al Yah 1 |  |  | 52.5E (settings-openpli-community) |  |
| 53.0E Ku (530) | 53.0E Express AM6 | 53.0E Express AM6 |  |  | 53.0E (settings-openpli-community) |  |
| 54.9E Ku (549) | 54.9E G-Sat 16 &amp; Yamal 402 | 54.9E G-Sat 16 &amp; Yamal 402 |  |  | 55.0E (settings-openpli-community) |  |
| 62.0E Ku (620) | 62.0E Ku-band Intelsat 39 | 62.0E Ku-band Intelsat 39 |  |  | 62.0E (settings-openpli-community) |  |
| 68.5E Ku (685) | 68.5E Ku-band Intelsat 20/36 | 68.5E Ku-band Intelsat 20 |  |  | 68.5E (settings-openpli-community) |  |
| 68.5E C (686) | 68.5E C-band Intelsat 20/36 | 68.5E C-band Intelsat 20 |  |  |  |  |
| 70.5E Ku (705) | 70.5E Eutelsat 70B | 70.5E Eutelsat 70B |  |  | 70.5E (settings-openpli-community) |  |
| 75.0E Ku (750) | 75.0E Ku-band ABS 2/2A | 75.0E Ku-band ABS 2/2A |  |  | 75.0E (settings-openpli-community) |  |

</details>

## Positions missing in a source (184)

Receiver scans are not listed: a scan only has the positions of its dish.

<details>
<summary>Show the 184 rows</summary>

| Position | Name | Missing in |
|---|---|---|
| 177.0W C (-1771) | 177.0W C-band NSS 9 | kingofsat, settings-openpli-community |
| 139.0W C (-1391) | 139.0W C-band SES 22 | kingofsat, settings-openpli-community |
| 135.0W C (-1351) | 135.0W C-band SES 19 | kingofsat, settings-openpli-community |
| 133.0W C (-1331) | 133.0W C-band Galaxy 33 | kingofsat, settings-openpli-community |
| 133.0W Ku (-1330) | 133.0W Ku-band Galaxy 33 | kingofsat, settings-openpli-community |
| 131.0W C (-1311) | 131.0W C-band SES 21 | kingofsat, settings-openpli-community |
| 127.0W C (-1271) | 127.0W C-band Galaxy 37/Horizons 4 | kingofsat, settings-openpli-community |
| 125.0W C (-1251) | 125.0W C-band Galaxy 30 | kingofsat, settings-openpli-community |
| 123.0W C (-1231) | 123.0W C-band Galaxy 18 | kingofsat, settings-openpli-community |
| 123.0W Ku (-1230) | 123.0W Ku-band Galaxy 18 | kingofsat, settings-openpli-community |
| 121.0W C (-1211) | 121.0W C-band Galaxy 31 | kingofsat, settings-openpli-community |
| 119.0W Ku (-1190) | 119.0W Anik F3 &amp; T8 &amp; EchoStar 14 | kingofsat, settings-openpli-community |
| 116.9W C (-1170) | 116.9W C-band Eutelsat 117 West A/B | kingofsat, settings-openpli-community |
| 116.9W Ku (-1169) | 116.9W Ku-band Eutelsat 117 West A/B | kingofsat, settings-openpli-community |
| 114.9W C (-1150) | 114.9W C-band Eutelsat 115 West B | kingofsat, settings-openpli-community |
| 114.9W Ku (-1149) | 114.9W Ku-band Eutelsat 115 West B | kingofsat, settings-openpli-community |
| 110.0W Ku (-1100) | 110.0W EchoStar 11 | kingofsat, settings-openpli-community |
| 107.3W C (-1074) | 107.3W C-band Anik F1R/G1 | kingofsat, settings-openpli-community |
| 105.0W C (-1051) | 105.0W C-band EchoStar 105/SES 11 | kingofsat, settings-openpli-community |
| 105.0W Ku (-1050) | 105.0W Ku-band EchoStar 105/SES 11 | kingofsat, settings-openpli-community |
| 102.9W Ka (-1031) | 102.9W Ka-band T12 &amp; SES 18 | kingofsat, settings-openpli-community |
| 102.9W C (-1030) | 102.9W C-band T12 &amp; SES 18 | kingofsat, settings-openpli-community |
| 100.9W C (-1010) | 100.9W C-band T16 &amp; SES 1 | kingofsat, settings-openpli-community |
| 100.9W Ku (-1009) | 100.9W Ku-band T16 &amp; SES 1 | kingofsat, settings-openpli-community |
| 99.1W C (-992) | 99.1W C-band Galaxy 16 &amp; T11/T14 | kingofsat, settings-openpli-community |
| 99.1W Ku (-991) | 99.1W Ku-band Galaxy 16 &amp; T11/T14 | kingofsat, settings-openpli-community |
| 97.0W C (-971) | 97.0W C-band Galaxy 19 | kingofsat, settings-openpli-community |
| 97.0W Ku (-970) | 97.0W Ku-band Galaxy 19 | kingofsat, settings-openpli-community |
| 93.1W C (-932) | 93.1W C-band Galaxy 35 | kingofsat, settings-openpli-community |
| 91.0W C (-911) | 91.0W C-band Galaxy 32 &amp; Nimiq 6 | kingofsat, settings-openpli-community |
| 89.0W C (-891) | 89.0W C-band Galaxy 36 | kingofsat, settings-openpli-community |
| 87.1W C (-872) | 87.1W C-band SES 2 &amp; TKSat 1 | kingofsat, settings-openpli-community |
| 87.1W Ku (-871) | 87.1W Ku-band SES 2 &amp; TKSat 1 | kingofsat, settings-openpli-community |
| 84.0W C (-841) | 84.0W C-band Star One D1 | kingofsat, settings-openpli-community |
| 81.0W Ku (-810) | 81.0W Arsat 2 | kingofsat, settings-openpli-community |
| 78.8W Ku (-788) | 78.8W Sky Mexico 1 | kingofsat, settings-openpli-community |
| 77.0W Ku (-770) | 77.0W QuetzSat 1 | kingofsat, settings-openpli-community |
| 75.0W C (-751) | 75.0W C-band Star One C3 | kingofsat, settings-openpli-community |
| 73.9W Ku (-739) | 73.9W Hispasat 74W-1 | kingofsat, settings-openpli-community |
| 72.7W Ku (-727) | 72.7W Nimiq 5 | kingofsat, settings-openpli-community |
| 71.8W Ku (-718) | 71.8W Arsat 1 | kingofsat, settings-openpli-community |
| 70.0W C (-701) | 70.0W C-band Star One C4/D2 | kingofsat, settings-openpli-community |
| 70.0W Ku (-700) | 70.0W Ku-band Star One C4/D2 | kingofsat, settings-openpli-community |
| 67.0W Ku (-670) | 67.0W SES 10 | kingofsat, settings-openpli-community |
| 65.1W C (-652) | 65.1W C-band Eutelsat 65 West A | kingofsat, settings-openpli-community |
| 65.1W Ku (-651) | 65.1W Ku-band Eutelsat 65 West A | kingofsat, settings-openpli-community |
| 63.0W Ku (-630) | 63.0W Telstar 19 Vantage | settings-openpli-community |
| 61.5W Ku (-615) | 61.5W EchoStar 16 | kingofsat, settings-openpli-community |
| 61.0W C (-611) | 61.0W C-band Amazonas 3/5/Nexus | kingofsat, settings-openpli-community |
| 61.0W Ku (-610) | 61.0W Ku-band Amazonas 3/5/Nexus | settings-openpli-community |
| 58.0W C (-581) | 58.0W C-band Intelsat 21 | settings-openpli-community |
| 58.0W Ku (-580) | 58.0W Ku-band Intelsat 21 | kingofsat, settings-openpli-community |
| 55.5W C (-556) | 55.5W C-band Intelsat 34 | settings-openpli-community |
| 53.0W C (-531) | 53.0W C-band | lyngsat, settings-openpli-community |
| 53.0W Ku (-530) | 53.0W Intelsat 23 | kingofsat, settings-openpli-community |
| 47.5W C (-476) | 47.5W C-band SES 14 | settings-openpli-community |
| 47.5W Ku (-475) | 47.5W | lyngsat, settings-openpli-community |
| 45.0W C (-451) | 45.0W C-band Intelsat 14 | settings-openpli-community |
| 45.0W Ku (-450) | 45.0W Ku-band Intelsat 14 | settings-openpli-community |
| 43.1W Ku (-431) | 43.1W Sky Brasil 1 | kingofsat, settings-openpli-community |
| 40.5W C (-406) | 40.5W C-band SES 6 | settings-openpli-community |
| 40.5W Ku (-405) | 40.5W Ku-band SES 6 | kingofsat, settings-openpli-community |
| 37.5W C (-376) | 37.5W C-band NSS 10 | settings-openpli-community |
| 37.5W Ku (-375) | 37.5W Telstar 11N | settings-openpli-community |
| 34.5W C (-346) | 34.5W C-band Intelsat 35e | settings-openpli-community |
| 31.6W Ku (-316) | 31.6W | lyngsat, settings-openpli-community |
| 31.4W Ku (-314) | 31.4W | lyngsat, settings-openpli-community |
| 27.5W C (-276) | 27.5W C-band | lyngsat, settings-openpli-community |
| 27.5W Ku (-275) | 27.5W | lyngsat, settings-openpli-community |
| 22.0W C (-221) | 22.0W C-band SES 4 | settings-openpli-community |
| 18.0W C (-181) | 18.0W C-band Intelsat 37e | settings-openpli-community |
| 18.0W Ku (-180) | 18.0W Ku-band Intelsat 37e | settings-openpli-community |
| 14.0W C (-141) | 14.0W C-band Express AM8 | settings-openpli-community |
| 9.1W Ku (-91) | 9.1W | lyngsat, settings-openpli-community |
| 8.0W C (-81) | 8.0W C-band Eutelsat 8 West B | settings-openpli-community |
| 7.0W Ka (-72) | 7.0W Ka-band Nilesat 201/301 &amp; Eutelsat 7 West A | kingofsat, settings-openpli-community |
| 4.0W Ku (-40) | 4.0W Dror 1 | kingofsat, settings-openpli-community |
| 3.0W C (-31) | 3.0W C-band ABS 3A | settings-openpli-community |
| 3.0W Ku (-30) | 3.0W Ku-band ABS 3A | settings-openpli-community |
| 0.8W C (-9) | 0.8W C-band Thor 5/6/7 &amp; Intelsat 10-02 | settings-openpli-community |
| 3.0E C (31) | 3.0E C-band Eutelsat 3B &amp; Rascom QAF 1R | settings-openpli-community |
| 4.8E C (49) | 4.8E C-band Astra 4A &amp; SES 5 | settings-openpli-community |
| 9.0E Ka (92) | 9.0E Ka-band Eutelsat 9B &amp; Ka-Sat 9A | kingofsat, settings-openpli-community |
| 10.0E C (101) | 10.0E C-band Eutelsat 10B | settings-openpli-community |
| 16.0E Ka (162) | 16.0E Ka-band Eutelsat 16D | kingofsat, settings-openpli-community |
| 17.0E Ku (170) | 17.0E Ku-band Amos 17 | settings-openpli-community |
| 17.0E C (171) | 17.0E C-band Amos 17 | settings-openpli-community |
| 20.0E C (201) | 20.0E C-band Arabsat 5C | settings-openpli-community |
| 25.5E Ka (257) | 25.5E Ka-band Es'hail 1 | kingofsat, settings-openpli-community |
| 26.0E C (261) | 26.0E C-band Badr 7/8 &amp; Es'hail 2 | settings-openpli-community |
| 30.5E Ku (305) | 30.5E Arabsat 5A/6A | settings-openpli-community |
| 33.0E Ku (330) | 33.0E | lyngsat, settings-openpli-community |
| 38.2E Ku (382) | 38.2E Ku-band Paksat MM1 | kingofsat, settings-openpli-community |
| 38.2E C (383) | 38.2E C-band Paksat MM1 | settings-openpli-community |
| 39.0E Ku (390) | 39.0E Hellas Sat 3/4 | settings-openpli-community |
| 40.0E Ku (400) | 40.0E Ku-band Express AM7 | settings-openpli-community |
| 40.0E C (401) | 40.0E C-band Express AM7 | settings-openpli-community |
| 42.0E Ka (422) | 42.0E Ka-band Türksat 3A/4A/5B/6A | kingofsat, settings-openpli-community |
| 42.5E Ku (425) | 42.5E Ku-band NigComSat 1R | kingofsat, settings-openpli-community |
| 42.5E C (426) | 42.5E C-band NigComSat 1R | kingofsat, settings-openpli-community |
| 46.0E C (461) | 46.0E C-band Azerspace 1 | settings-openpli-community |
| 49.0E C (491) | 49.0E C-band Yamal 601 | settings-openpli-community |
| 50.0E Ku (500) | 50.0E Türksat 4B | settings-openpli-community |
| 50.5E Ku (505) | 50.5E | lyngsat, settings-openpli-community |
| 51.5E C (516) | 51.5E C-band Belintersat 1 | settings-openpli-community |
| 54.9E C (550) | 54.9E C-band | lyngsat, settings-openpli-community |
| 56.0E Ku (560) | 56.0E Express AT2 | settings-openpli-community |
| 57.0E Ku (570) | 57.0E Ku-band NSS 12 | settings-openpli-community |
| 57.0E C (571) | 57.0E C-band NSS 12 | settings-openpli-community |
| 58.5E Ku (585) | 58.5E KazSat 3 | settings-openpli-community |
| 62.0E C (621) | 62.0E C-band Intelsat 39 | settings-openpli-community |
| 64.2E C (643) | 64.2E C-band | lyngsat, settings-openpli-community |
| 65.0E Ku (650) | 65.0E Amos 4 | settings-openpli-community |
| 66.0E Ku (660) | 66.0E Ku-band Intelsat 17 | settings-openpli-community |
| 66.0E C (661) | 66.0E C-band Intelsat 17 | settings-openpli-community |
| 68.5E C (686) | 68.5E C-band Intelsat 20/36 | settings-openpli-community |
| 72.1E Ku (721) | 72.1E | lyngsat, settings-openpli-community |
| 72.1E C (722) | 72.1E C-band Intelsat 22 | settings-openpli-community |
| 75.0E C (751) | 75.0E C-band ABS 2/2A | settings-openpli-community |
| 76.5E Ku (765) | 76.5E Ku-band Apstar 7 | kingofsat, settings-openpli-community |
| 76.5E C (766) | 76.5E C-band Apstar 7 | kingofsat, settings-openpli-community |
| 78.5E Ku (785) | 78.5E Ku-band Thaicom 6/8 | kingofsat, settings-openpli-community |
| 78.5E C (786) | 78.5E C-band Thaicom 6/8 | kingofsat, settings-openpli-community |
| 80.0E Ku (800) | 80.0E Express 80 | kingofsat, settings-openpli-community |
| 83.0E Ku (830) | 83.0E Ku-band G-Sat 10/24/30 | kingofsat, settings-openpli-community |
| 83.0E C (831) | 83.0E C-band G-Sat 10/24/30 | kingofsat, settings-openpli-community |
| 87.5E C (876) | 87.5E C-band ChinaSat 12 | kingofsat, settings-openpli-community |
| 88.0E Ku (880) | 88.0E Ku-band ST 2 | kingofsat, settings-openpli-community |
| 88.0E C (881) | 88.0E C-band ST 2 | kingofsat, settings-openpli-community |
| 90.0E Ku (900) | 90.0E Ku-band Yamal 401 | kingofsat, settings-openpli-community |
| 90.0E C (901) | 90.0E C-band Yamal 401 | kingofsat, settings-openpli-community |
| 91.5E Ku (915) | 91.5E Ku-band Measat 3b/3d | kingofsat, settings-openpli-community |
| 91.5E C (916) | 91.5E C-band Measat 3b/3d | kingofsat, settings-openpli-community |
| 93.5E Ku (935) | 93.5E Ku-band G-Sat 15/17 | kingofsat, settings-openpli-community |
| 93.5E C (936) | 93.5E C-band G-Sat 15/17 | kingofsat, settings-openpli-community |
| 95.0E Ku (950) | 95.0E SES 8/12 | kingofsat, settings-openpli-community |
| 96.5E C (966) | 96.5E C-band Express 103 | kingofsat, settings-openpli-community |
| 97.3E Ku (973) | 97.3E G-Sat 9 | kingofsat, settings-openpli-community |
| 98.0E C (981) | 98.0E C-band ChinaSat 11 | kingofsat, settings-openpli-community |
| 100.5E Ku (1005) | 100.5E Ku-band AsiaSat 5 | kingofsat, settings-openpli-community |
| 100.5E C (1006) | 100.5E C-band AsiaSat 5 | kingofsat, settings-openpli-community |
| 103.0E Ku (1030) | 103.0E Ku-band Express AMU3 | kingofsat, settings-openpli-community |
| 103.0E C (1031) | 103.0E C-band Express AMU3 | kingofsat, settings-openpli-community |
| 105.5E Ku (1055) | 105.5E Ku-band AsiaSat 7 | kingofsat, settings-openpli-community |
| 105.5E C (1056) | 105.5E C-band AsiaSat 7 | kingofsat, settings-openpli-community |
| 108.1E Ku (1081) | 108.1E Ku-band SES 7/9 &amp; Merah Putih | kingofsat, settings-openpli-community |
| 108.1E C (1082) | 108.1E C-band SES 7/9 &amp; Merah Putih | kingofsat, settings-openpli-community |
| 113.0E Ku (1130) | 113.0E Koreasat 5A | kingofsat, settings-openpli-community |
| 115.5E C (1156) | 115.5E C-band ChinaSat 6E | kingofsat, settings-openpli-community |
| 116.0E Ku (1160) | 116.0E Koreasat 6A/7 | kingofsat, settings-openpli-community |
| 118.0E Ku (1180) | 118.0E Telkom 3S | kingofsat, settings-openpli-community |
| 119.1E Ku (1191) | 119.1E Ku-band Bangladesh 1 | kingofsat, settings-openpli-community |
| 119.1E C (1192) | 119.1E C-band Bangladesh 1 | kingofsat, settings-openpli-community |
| 120.0E C (1201) | 120.0E C-band AsiaSat 6/Thaicom 7 | kingofsat, settings-openpli-community |
| 122.0E Ku (1220) | 122.0E Ku-band AsiaSat 9 | kingofsat, settings-openpli-community |
| 122.0E C (1221) | 122.0E C-band AsiaSat 9 | kingofsat, settings-openpli-community |
| 124.0E Ku (1240) | 124.0E JCSAT 4B | kingofsat, settings-openpli-community |
| 125.0E C (1251) | 125.0E C-band ChinaSat 6D | kingofsat, settings-openpli-community |
| 128.0E Ku (1280) | 128.0E JCSAT 3A | kingofsat, settings-openpli-community |
| 128.5E Ku (1285) | 128.5E Ku-band LaoSat 1 | kingofsat, settings-openpli-community |
| 128.5E C (1286) | 128.5E C-band LaoSat 1 | kingofsat, settings-openpli-community |
| 131.9E Ku (1319) | 131.9E Vinasat 1/2 | kingofsat, settings-openpli-community |
| 134.0E Ku (1340) | 134.0E Ku-band Apstar 6C | kingofsat, settings-openpli-community |
| 134.0E C (1341) | 134.0E C-band Apstar 6C | kingofsat, settings-openpli-community |
| 138.0E Ku (1380) | 138.0E Ku-band Telstar 18 Vantage | kingofsat, settings-openpli-community |
| 138.0E C (1381) | 138.0E C-band Telstar 18 Vantage | kingofsat, settings-openpli-community |
| 140.0E Ku (1400) | 140.0E Express AM5 | kingofsat, settings-openpli-community |
| 144.0E Ku (1440) | 144.0E JCSAT 144C | kingofsat, settings-openpli-community |
| 145.0E C (1451) | 145.0E C-band Express AMU7 | kingofsat, settings-openpli-community |
| 146.0E C (1461) | 146.0E C-band Nusantara Satu | kingofsat, settings-openpli-community |
| 150.5E C (1506) | 150.5E C-band BRIsat | kingofsat, settings-openpli-community |
| 154.0E Ku (1540) | 154.0E Ku-band JCSAT 2B | kingofsat, settings-openpli-community |
| 154.0E C (1541) | 154.0E C-band JCSAT 2B | kingofsat, settings-openpli-community |
| 156.0E Ku (1560) | 156.0E Optus 10 | kingofsat, settings-openpli-community |
| 159.0E C (1591) | 159.0E C-band ABS 6 | kingofsat, settings-openpli-community |
| 160.0E Ku (1600) | 160.0E Measat 3a &amp; Koreasat 6 | kingofsat, settings-openpli-community |
| 162.0E Ku (1620) | 162.0E Superbird B3 | kingofsat, settings-openpli-community |
| 166.0E Ku (1660) | 166.0E Ku-band Intelsat 19 | kingofsat, settings-openpli-community |
| 166.0E C (1661) | 166.0E C-band Intelsat 19 | kingofsat, settings-openpli-community |
| 169.0E C (1691) | 169.0E C-band Horizons 3e | kingofsat, settings-openpli-community |
| 172.0E Ku (1720) | 172.0E Ku-band Eutelsat 172B | kingofsat, settings-openpli-community |
| 172.0E C (1721) | 172.0E C-band Eutelsat 172B | kingofsat, settings-openpli-community |
| 180.0E Ku (1800) | 180.0E Ku-band Intelsat 18 | kingofsat, settings-openpli-community |
| 180.0E C (1801) | 180.0E C-band Intelsat 18 | kingofsat, settings-openpli-community |

</details>

## Proposals from receivers (0)

One receiver account that is not trusted (curated/trusted-receivers.json) changes nothing in satellites.xml: what it reports differently is listed here. A scan of a second account (or a trusted one) confirms it; a maintainer can also approve it by hand. A transponder that only the receivers of one account report (trusted or not) needs a second account: it is listed here as "would add it".

None.

## Maintainers' corrections (0)

curated/satellites/corrections.json: corrections the maintainers made by hand, each with its reason and evidence. "add": the line as it should be, a vote of the source "maintainers' corrections" with weight 10, more than all other sources together (it wins every field and confirms the line alone; provenance/satellites/ names it). "remove": the matching lines are left out (they leave after REMOVE_AFTER_DAYS days, like any line).

None.

## Satellite names not in curated/satellites/names.json (2)

These positions are not in the maintainers' list of names, order and flags: the name comes from the previous output, else the heaviest source; flags 1. A maintainer adds them to curated/satellites/names.json (docs/maintainers/).

| Position | Name used |
|---|---|
| 38.2E Ku (382) | 38.2E Ku-band Paksat MM1 |
| 154.0E C (1541) | 154.0E C-band JCSAT 2B |

## Services

| Delivery | Group | Transponders | Services | New | Gone | Kept for now |
|---|---|---|---|---|---|---|
| satellite | [0.8W](../services/satellites/0.8w/services.json) | 31 | 376 | 0 | 0 | 0 |
| satellite | [1.9E](../services/satellites/1.9e/services.json) | 11 | 47 | 0 | 0 | 0 |
| satellite | [10.0E](../services/satellites/10.0e/services.json) | 4 | 8 | 0 | 0 | 0 |
| satellite | [13.0E](../services/satellites/13.0e/services.json) | 70 | 1187 | 0 | 0 | 0 |
| satellite | [14.0W](../services/satellites/14.0w/services.json) | 5 | 23 | 0 | 0 | 0 |
| satellite | [15.0W](../services/satellites/15.0w/services.json) | 3 | 78 | 0 | 0 | 0 |
| satellite | [16.0E](../services/satellites/16.0e/services.json) | 28 | 274 | 0 | 0 | 0 |
| satellite | [17.0E](../services/satellites/17.0e/services.json) | 2 | 22 | 0 | 0 | 0 |
| satellite | [18.0W](../services/satellites/18.0w/services.json) | 2 | 14 | 0 | 0 | 0 |
| satellite | [19.2E](../services/satellites/19.2e/services.json) | 81 | 900 | 0 | 0 | 0 |
| satellite | [20.0E](../services/satellites/20.0e/services.json) | 5 | 26 | 0 | 0 | 0 |
| satellite | [21.5E](../services/satellites/21.5e/services.json) | 10 | 30 | 0 | 0 | 1 |
| satellite | [22.0W](../services/satellites/22.0w/services.json) | 4 | 71 | 0 | 0 | 0 |
| satellite | [23.5E](../services/satellites/23.5e/services.json) | 25 | 605 | 0 | 0 | 0 |
| satellite | [24.5W](../services/satellites/24.5w/services.json) | 1 | 1 | 0 | 0 | 0 |
| satellite | [25.5E](../services/satellites/25.5e/services.json) | 2 | 9 | 0 | 0 | 0 |
| satellite | [26.0E](../services/satellites/26.0e/services.json) | 46 | 539 | 0 | 0 | 66 |
| satellite | [28.2E](../services/satellites/28.2e/services.json) | 46 | 566 | 0 | 0 | 0 |
| satellite | [3.0E](../services/satellites/3.0e/services.json) | 20 | 135 | 0 | 0 | 0 |
| satellite | [3.0W](../services/satellites/3.0w/services.json) | 2 | 17 | 0 | 0 | 0 |
| satellite | [30.0W](../services/satellites/30.0w/services.json) | 11 | 80 | 0 | 0 | 0 |
| satellite | [30.5E](../services/satellites/30.5e/services.json) | 4 | 7 | 0 | 0 | 0 |
| satellite | [31.0E](../services/satellites/31.0e/services.json) | 1 | 1 | 0 | 0 | 0 |
| satellite | [34.5W](../services/satellites/34.5w/services.json) | 4 | 52 | 0 | 0 | 0 |
| satellite | [36.0E](../services/satellites/36.0e/services.json) | 10 | 34 | 0 | 0 | 0 |
| satellite | [38.2E](../services/satellites/38.2e/services.json) | 11 | 25 | 0 | 0 | 0 |
| satellite | [39.0E](../services/satellites/39.0e/services.json) | 13 | 89 | 0 | 0 | 0 |
| satellite | [4.8E](../services/satellites/4.8e/services.json) | 15 | 80 | 0 | 0 | 10 |
| satellite | [40.5W](../services/satellites/40.5w/services.json) | 24 | 169 | 0 | 0 | 0 |
| satellite | [42.0E](../services/satellites/42.0e/services.json) | 34 | 315 | 0 | 0 | 1 |
| satellite | [46.0E](../services/satellites/46.0e/services.json) | 6 | 40 | 0 | 0 | 0 |
| satellite | [47.5W](../services/satellites/47.5w/services.json) | 2 | 13 | 0 | 0 | 0 |
| satellite | [49.0E](../services/satellites/49.0e/services.json) | 4 | 10 | 0 | 0 | 0 |
| satellite | [5.0W](../services/satellites/5.0w/services.json) | 4 | 134 | 0 | 0 | 0 |
| satellite | [50.0E](../services/satellites/50.0e/services.json) | 2 | 2 | 0 | 0 | 0 |
| satellite | [51.5E](../services/satellites/51.5e/services.json) | 3 | 4 | 0 | 0 | 0 |
| satellite | [52.0E](../services/satellites/52.0e/services.json) | 12 | 153 | 0 | 0 | 0 |
| satellite | [52.5E](../services/satellites/52.5e/services.json) | 4 | 53 | 0 | 0 | 0 |
| satellite | [53.0E](../services/satellites/53.0e/services.json) | 7 | 27 | 0 | 0 | 0 |
| satellite | [54.9E](../services/satellites/54.9e/services.json) | 3 | 31 | 0 | 0 | 0 |
| satellite | [55.5W](../services/satellites/55.5w/services.json) | 29 | 138 | 0 | 0 | 0 |
| satellite | [57.0E](../services/satellites/57.0e/services.json) | 4 | 40 | 0 | 0 | 1 |
| satellite | [58.0W](../services/satellites/58.0w/services.json) | 13 | 71 | 0 | 0 | 0 |
| satellite | [62.0E](../services/satellites/62.0e/services.json) | 3 | 4 | 0 | 0 | 0 |
| satellite | [66.0E](../services/satellites/66.0e/services.json) | 11 | 81 | 0 | 0 | 0 |
| satellite | [68.5E](../services/satellites/68.5e/services.json) | 32 | 228 | 0 | 0 | 0 |
| satellite | [7.0E](../services/satellites/7.0e/services.json) | 8 | 29 | 0 | 0 | 0 |
| satellite | [7.0W](../services/satellites/7.0w/services.json) | 50 | 511 | 0 | 0 | 0 |
| satellite | [70.5E](../services/satellites/70.5e/services.json) | 3 | 3 | 0 | 0 | 0 |
| satellite | [75.0E](../services/satellites/75.0e/services.json) | 1 | 1 | 0 | 0 | 0 |
| satellite | [8.0W](../services/satellites/8.0w/services.json) | 25 | 260 | 0 | 0 | 0 |
| satellite | [9.0E](../services/satellites/9.0e/services.json) | 15 | 90 | 0 | 0 | 0 |

## One file per source

What every open list and feed says on its own, in the same layout as satellites.xml: the lines as the source gives them, positions aligned like the combined file, the satellite names of that source. Receiver scans have no file of their own.

| File | Satellites | Transponders | Source | Licence |
|---|---|---|---|---|
| [sources/satellites/kingofsat.xml](../sources/satellites/kingofsat.xml) | 96 | 4288 | the feed `inputs/feeds/kingofsat.json`: transponder values the maintainers take from the public website kingofsat.net | the terms of kingofsat.net apply to its data; the transponder parameters are shared as facts |
| [sources/satellites/lyngsat.xml](../sources/satellites/lyngsat.xml) | 210 | 3302 | the feed `inputs/feeds/lyngsat.json`: transponder values the maintainers take from the public website lyngsat.com | the terms of lyngsat.com apply to its data; the transponder parameters are shared as facts |
| [sources/satellites/sat-si.xml](../sources/satellites/sat-si.xml) | 5 | 232 | the feed `inputs/feeds/sat-si.json`: the transponder lists satellite operators broadcast themselves, unencrypted (per transponder its own row in the NIT, the NIT of SES, FastScan of M7 Group), read with a receiver | service information broadcast in the clear (ETSI EN 300 468); the transponder parameters are shared as facts |
| [sources/satellites/settings-openpli-community.xml](../sources/satellites/settings-openpli-community.xml) | 38 | 825 | [HansSettings](https://gitlab.openpli.org/openpli/hanssettings), the lamedb of e2_hanssettings_9e_13e_19e_23e_28e_AND_rotating | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), by HansSettings: attribution required, no commercial use |

## Kept for now (6)

Transponders of the previous output that their sources no longer support enough. They stay until they have been missing on 3 different days in a row (repository variable REMOVE_AFTER_DAYS).

| Position | Satellite | Transponder | Missing on days |
|---|---|---|---|
| 48 | 4.8E Ku-band Astra 4A & SES 5 | 11727 H | 1 of 3 |
| 425 | 42.5E Ku-band NigComSat 1R | 12578 V | 1 of 3 |
| 571 | 57.0E C-band NSS 12 | 3941 L | 1 of 3 |
| 865 | 86.5E KazSat 2 | 11664 V | 1 of 3 |
| 865 | 86.5E KazSat 2 | 11674 V | 1 of 3 |
| 1251 | 125.0E C-band ChinaSat 6D | 3886 V | 1 of 3 |

## Output check (1)

Errors stop the publication; warnings are published. Positions are also checked against enigma2's reader (a position listed twice) and, for information, against ITU, CelesTrak and the operators.

| Level | Finding |
|---|---|
| warning | 37.5W: 2 different satellite names: NSS 10 at 37.5W C (-376); Telstar 11N at 37.5W Ku (-375) |

## Plausibility: satellites.xml (118)

Values of a line that can not exist together by the standards (dvbgen/plausibility.py). Impossible values are errors that stop the publication; the other checks are warnings only. Every line: "Check these lines" on the page of its position in reports/satellites/.

| Check | Lines |
|---|---|
| downlink outside the C, Ku and Ka bands | 3 |
| occupied bandwidth above 72 MHz | 4 |
| DVB-S with a modulation, code rate or stream DVB-S does not have | 1 |
| DVB-S2 with a code rate its modulation does not have | 11 |
| carriers of one position and polarization overlap (possible duplicate: old and new version) | 99 |

## Per position (154)

satellites.xml has 3354 lines on 211 positions; 6 of them wait to be removed. Every row is on the page of its position in reports/satellites/. 

| On the pages | Rows |
|---|---|
| Sources disagree | 240 |
| Not in the list | 3101 |
| Check these lines | 208 |

| Not in the list, because | Lines |
|---|---|
| too few sources | 3093 |
| other polarization | 8 |
