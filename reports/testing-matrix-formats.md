# Test matrix: formats and workflows

Made from [testing-matrix.json](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-matrix.json). How the tests are done: [testing-register.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-register.md). Can you help? [testing.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing.md). All tables: [testing-matrix.md](testing-matrix.md); [enigma2 plugin](testing-matrix-enigma2.md), [tuners and command line](testing-matrix-receivers.md), [receiver models](testing-matrix-models.md), [channel-lists-update.sh and the lite plugin](testing-matrix-scripts.md), [Neutrino, shells and downloaders](testing-matrix-neutrino.md), [lists per country and per position](testing-matrix-lists.md), [lists per country, Neutrino and VDR](testing-matrix-lists-clients.md).

- ✅: tested on a real receiver (or a real run on GitHub), with the current code
- ❔: tested on a receiver, but the version was not written down: it may be older than the current code
- 🕓: tested on a receiver, but with an older version than the current code: needs a retest
- 📦: tested in a container of the image rootfs (QEMU): the image's own shell, BusyBox, Python, opkg and OpenSSL, with fixtures of real boxes instead of tuners; no enigma2 screens, tuners or standby
- 📦🕓: tested in such a container, but with an older or unknown version
- 🧪: only automated tests: CI with stand-ins, fixtures or a fake root, or a check with the real program without a tuner; where the evidence says so, only a code review
- ⚠️: tested, known problem
- 🧰: can not be tested with the test farm as it is: something is needed (N..., see "What is needed")
- ❌: not tested
- n/a: does not apply

A cell names the evidence (B = a real receiver or run, K = a known problem, C = automated tests, S = a check with the real program, R = a run in a container of the image rootfs) and what is needed (N, under [What is needed](#what-is-needed)); the evidence is listed under the first table of this page that uses it. In the image columns ❌ means: not run on that image yet; the CI column says whether the tests cover the logic. `🕓 B5 · 📦 R3`: the box test is older than the code, the rootfs run R3 is current ([how the age is worked out](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-register.md#the-age-of-a-test)).

**This page: 101 combinations: ✅ 0, ❔ 10, 🕓 5, 📦 0, 📦🕓 0, 🧪 40, ⚠️ 0, 🧰 3, ❌ 28, n/a 15**; all pages: 964 combinations: ✅ 0, ❔ 23, 🕓 237, 📦 0, 📦🕓 228, 🧪 194, ⚠️ 1, 🧰 21, ❌ 204, n/a 56 (state of 2026-12-23).

## Formats: program × list

The published files of the `results` branch, by the program that reads them. "Real tuner" means a scan or zap with the list on real hardware. dvb-format-convert converts the channels a scan found (these initial-tuning files have no channel names, which VDR's format needs: converted directly, every entry is skipped), so that row needs a tuner too.

| Format, read by | satellites | cables | terrestrial |
| --- | :---: | :---: | :---: |
| enigma2 format, CI (enigma2's reader ported) | 🧪 C19 | 🧪 C19 | 🧪 C19 |
| enigma2 format, OpenATV 8.0 and 7.6 real tuner | ❔ B1 B2 B19 | ❌ N7 | ❌ N7 |
| enigma2 format, OpenPLi 9.2 / OpenViX 6.9 | 🕓 B3 B4 B17 | ❌ N7 | ❌ N7 |
| enigma2 format, atsc.xml (cables: QAM-B, terrestrial: 8VSB), real tuner | n/a | 🧰 N13 | 🧰 N13 |
| enigma2 format, VTi, DreamOS, Python 2 images | 🕓 B22 | ❌ N7 | ❌ N7 |
| dvbv5, CI (libdvbv5 tables) | 🧪 C20 | 🧪 C20 | 🧪 C20 |
| dvbv5, read by libdvbv5 1.26 | 🧪 S1 | 🧪 S1 | 🧪 S1 |
| dvbv5, dvbv5-scan real tuner | ❌ | ❌ N7 | ❌ N7 |
| dvbv5, TVHeadend | 🕓 B70 B87 | ❌ N7 | ❌ N7 |
| dvbv5, VDR (dvb-format-convert) | ❌ | ❌ N7 | ❌ N7 |
| dvbv5, w_scan_cpp | ❌ | ❌ N7 | ❌ N7 |
| dvbv5, Kodi through a back-end | 🕓 B87 | ❌ N7 | ❌ N7 |
| Neutrino format, CI | 🧪 C21 | 🧪 C21 | 🧪 C21 |
| Neutrino format, NI-Neutrino real tuner | ❔ B9 B88 | ❌ N7 | ❌ N7 |
| Neutrino format, other forks | ❌ | ❌ N7 | ❌ N7 |
| VDR channels.conf, CI | 🧪 C30 | 🧪 C30 | 🧪 C30 |
| VDR channels.conf, read by VDR 2.6.0 (no tuner) | 🧪 S2 | 🧪 S2 | 🧪 S2 |
| VDR channels.conf, VDR with SAT>IP real tuner | 🕓 B70 B87 | ❌ N7 | ❌ N7 |
| enigma2 satellites.xml in ProgDVB 7.80.2, list of satellites (no tuner) | 🧪 S4 | n/a | n/a |
| DVBViewer/TransEdit lists, CI | 🧪 C41 | n/a | n/a |
| DVBViewer/TransEdit lists, the programs | ❌ N12 | n/a | n/a |
| Kaffeine scanfile.dvb, CI | 🧪 C41 | 🧪 C41 | 🧪 C41 |
| Kaffeine scanfile.dvb, read by Kaffeine's parser (no tuner) | 🧪 S3 | 🧪 S3 | 🧪 S3 |
| Satlink ST-6986 user_db.bin (experimental), CI | 🧪 C44 | n/a | n/a |
| Satlink ST-6986 user_db.bin (experimental), loaded into the meter | 🧪 S5 | n/a | n/a |
| Satlook Micro .smd (experimental), CI | 🧪 C45 | n/a | n/a |
| Satlook Micro .smd (experimental), loaded into the meter | 🧪 S6 | n/a | n/a |

81 combinations: ✅ 0, ❔ 2, 🕓 5, 📦 0, 📦🕓 0, 🧪 30, ⚠️ 0, 🧰 2, ❌ 27, n/a 15.

- **B1**: 2026-12-18/19, VU+ Solo4K and VU+ Uno4K SE, OpenATV 8.0.1, DVB-S2 FBC tuner, one dish with 13.0E, 19.2E, 23.5E and 28.2E: full scan, upload, pull request and automatic merge (receiver pull requests #33 and #34), with signal values per transponder. *Version `77d09d6402` or older.*
- **B2**: 2026-12-19, VU+ Uno4K, OpenATV 8.0.1, no satellite input (no tuner configured): satellites.xml updated from formats/enigma2, self-test; the scan is skipped as it should be. *Version not known.*
- **B3**: 2026-12-13, VU+ Solo4K, OpenPLi 9.2 (Python 3.9) in a multiboot slot, plugin 1.0 (before the rename): install, start-up check, first question, screens, settings page opens, satellites.xml update (the image reads /etc/enigma2/satellites.xml), the line "what's new", back to the image's file, self-test on the TV and on the command line, tune test on 19.2E. *Version `b0747bd772` or older.*
- **B4**: 2026-12-13, VU+ Solo4K, OpenViX 6.9 (Python 3.14) in a multiboot slot, plugin 1.0 (before the rename): the same as B3; back to the image's file and the restart question only through the command line. *Version `b0747bd772` or older.*
- **B9**: 2026-12-19, VU+ Solo4K, NI-Neutrino nightly (2026.12) in a multiboot slot, DVB-S2 FBC: satellites.xml of formats/neutrino loaded (210 positions); transponder scan of 19.2E: 94 of 94 transponders, 1033 services; zapping works; `pzapit -c` only adds to the loaded list. *Version not known.*
- **B17**: 2026-12-19, VU+ Solo4K, OpenViX 6.9 (Python 3.14) in a multiboot slot, plugin of main 8f6aea7eb: install, --self-test, welcome and main screen, the sub-screens (Update lists, Contribute scans, Advanced), satellites.xml update through the plugin's own code with the lists served from a local copy (the repository was private), unchanged on the second run, enigma2 reads the list after a GUI restart (210 positions), what's new, back to the image's file (--restore-satellites image). The transponder check was not tried. *Version `8f6aea7eb4`.*
- **B19**: 2026-12-19, VU+ Solo4K, OpenATV 7.6.0 (Python 3.13) in a multiboot slot. Plugin of main 8f6aea7eb: install, --self-test, welcome and main screen, satellites.xml update (lists served from a local copy), unchanged, enigma2 reads the list after a GUI restart, tune test on 19.2E (tuner A locked, 10773 H), back to the image's file; the sub-screens and what's new failed (TypeError: 'list' object is not callable: a screen attribute hid Screen.keys()). Fixed and tested again with main 47a59c747c: install, Update lists, Contribute scans with the consent screen, dish size and satellites per dish, Advanced, what's new, an update over the image's own list without the question about a very different list, cables.xml and terrestrial.xml with --dry-run --pretend-tuner; the debug log shows no TypeError. *Version `8f6aea7eb4`.*
- **B22**: 2026-12-19, VU+ Solo4K, OpenATV 6.4 (Python 2.7) in a multiboot slot, bash, GNU wget 1.20.3, channel-lists-update.sh with a local copy of the lists (-s). Main 04baf9cbb: status, -n, install, unchanged, restore, cron and uncron; enigma2 starts with the list. cables.xml was refused (22 of the 114 provider names of the image's list); fixed and tested again with main 47a59c747c: -n and -l all over the image's lists without -f, unchanged on the second run, a shortened cables.xml of this project still refused (more than 10% of the providers missing), restore (the image's cables.xml unchanged), the GUI restart hint works in a shell without login. The plugin does not install there (opkg refuses its python3 dependencies, as it should). *Version `04baf9cbb7`.*
- **B70**: 2026-12-19, VU+ Solo4K (OpenATV 8.0.1, FBC) as SAT>IP server (minisatip), TVHeadend 4.3 and VDR 2.6.9 (satip 2.4.1) on a PC: TVHeadend muxes from our dvbv5 files of 19.2E/28.2E, 87 of 94 and 47 of 57 locked and scanned (misses: low symbol rates, 16APSK, weak beams; APSK/16 lines skipped by TVHeadend); VDR with our channels.conf: Das Erste HD streamed, a transponder line gave 16 new channels. *Version `a2d0225ef8` or older.*
- **B87**: 2026-12-22, VU+ Solo4K (OpenATV 8.0.1, FBC) as SAT>IP server (minisatip), TVHeadend 4.3, Kodi 21.2 with pvr.hts 21.2.6 and VDR 2.6.9 in containers on a PC: the dvbv5 list of 19.2E put into TVHeadend by clients/tvheadend and scanned, 87 of 94 locked, 1235 services (the 7 misses are those of B70: low symbol rates, 16APSK through SAT>IP, one weak carrier, one occasional feed); Kodi shows every channel of TVHeadend (432) and plays Das Erste HD; VDR streams it with our channels.conf. The lists of 9.0E (multistream, PLS), a cable and a DVB-T2 network were put into TVHeadend too and read back the same, without a tuner. *Version `a5dc236b9b`.*
- **B88**: 2026-12-23, Coolstream Trinity Duo (kronos_v2, DVB-S2, AVL6211, not FBC), NI-Neutrino nightly 2025-04-13, DiSEqC 1.0 with four positions: satellites.xml of formats/neutrino loaded (210 positions); transponder scan by the menu, NIT off: 13.0E 72 of 77 locked, 1272 services; 19.2E 88 of 94, 1083; 23.5E 25 of 25, 665; 28.2E 48 of 56, 602 (no 16APSK with this tuner). *Version `82644520eb`.*
- **C19**: tests/formats/test_enigma2_parse.py and scripts/checks/enigma2_parse.py: every list read the way enigma2 reads it, at every results run.
- **C20**: tests/formats/test_dvbv5.py and scripts/results/export_format.py --check dvbv5: every file checked against the tables of libdvbv5 and read back by the dtv-scan-tables reader.
- **C21**: tests/formats/test_neutrino.py (golden files in tests/data/neutrino/) and scripts/results/export_format.py --check neutrino.
- **C30**: tests/formats/test_vdr.py (golden files in tests/data/vdr/, every parameter field against an independent copy of VDR's ToString) and scripts/results/export_format.py --check vdr.
- **C41**: tests/formats/test_dvbviewer.py and tests/formats/test_kaffeine.py (expected files in tests/data/dvbviewer/ and tests/data/kaffeine/, written by hand from the documented format and from Kaffeine's parser) and scripts/results/export_format.py --check.
- **C44**: tests/formats/test_satlink.py: user_db.bin written out by hand byte for byte, read back, damaged, with every limit, and a run that goes on when the format fails.
- **C45**: tests/formats/test_satlook.py: a .smd list written out by hand byte for byte, read back, damaged, the choice per region, the limits, and a run that goes on when the format fails.
- **S1**: 2026-12-19: all 1631 dvbv5 files of the results branch read by libdvbv5 (v4l-utils 1.26) on a PC, without a tuner.
- **S2**: 2026-12-19: VDR 2.6.0 with vdr-plugin-satip 2.4.1 (Ubuntu 22.04 packages) on a PC, without a tuner: every file of formats/vdr/ and every services/*/*/channels.conf of the results branch put together (39073 channel lines) loaded without an error, 13003 channels after VDR dropped the duplicate IDs (one transponder in several regions); every line SVDRP LSTC shows is the line written. channel-lists-update-vdr.sh installed files of the branch with their checksums.
- **S3**: 2026-12-22: the scan file parser of Kaffeine (commit 7ffac9eb, Qt 6, Debian 13 in a container, without a tuner) read the complete scanfile.dvb: 1968 sections, 29757 lines, no warning, every line written back the same.
- **S4**: 2026-12-22: ProgDVB 7.80.2 x64 on Windows, without a tuner: satellites.xml in its Transponders folder is read, with every position in the list of satellites (the values of the transponders not checked); .ini files in that folder are not read. ProgDVB: use satellites.xml.
- **S5**: 2026-12-27: Satlink ST-6986, firmware 3.26: a user_db.bin with the same bytes as this format makes of the lists of that day, with only the DiSEqC ports set, loaded through USB Upgrade; the backup made after that had all 87 satellites and 1622 transponders with the same values, and a scan of one transponder on each of four satellites found channels.
- **S6**: 2026-12-27: Satlook Micro G2, firmware smG2HD-125-EU: europe.smd of this format sent with Emitor Editor and read back: all 100 transponder positions the same byte for byte; the meter filled in an empty sixth EasyFind preset, and since then the format writes six. After an update of the firmware to smG2HD-132-EU the meter still showed the version and the date of this list; positions 44 (19.2E, 11127 V) and 59 (28.2E, 11264 V) locked. Positions with 18 V or 22 kHz (45, 46, 47, 58, 60, 61) did not lock, while a receiver works on the same cable: probably a fault of this meter, not measured.

## Workflows on GitHub

What runs in this repository. A real run of the release has not happened yet: there is no public release.

| Workflow, job | CI | Real run |
| --- | :---: | :---: |
| receiver-uploads: check of a receiver pull request | 🧪 C22 | ❔ B10 |
| receiver-uploads: automatic merge | 🧪 C22 | ❔ B10 |
| receiver-uploads: account that is not trusted | 🧪 C22 | 🧰 N3 |
| results: generator, checks, publication | 🧪 C23 | ❔ B11 |
| results: dvbv5 and Neutrino export | 🧪 C20 | ❔ B11 |
| results: VDR export | 🧪 C30 | ❔ B11 |
| cables-terrestrial-sources | 🧪 C23 | ❔ B11 |
| satellites-operators | 🧪 C23 | ❔ B11 |
| site | 🧪 C23 | ❔ B11 |
| release: package, feed, attached scripts | 🧪 C24 | ❌ N11 |

20 combinations: ✅ 0, ❔ 8, 🕓 0, 📦 0, 📦🕓 0, 🧪 10, ⚠️ 0, 🧰 1, ❌ 1, n/a 0.

- **B10**: 2026-12-18/19: real runs on GitHub (pull_request_target from a fork): the check passed and the pull requests were merged automatically. *Version not known.*
- **B11**: Real runs on GitHub since December 2026 (push, schedule or by hand). *Version not known.*
- **C22**: tests/receiver_pr/ (test_check_receiver_pr.py, test_gate_receiver.py, test_trust.py, test_untrusted_alone.py): the pull request check, trusted and not trusted accounts; pull requests open at the same time (earlier open ones count for the receiver limit, a receiver changed on main is not merged), and the generator check with cables.xml and terrestrial.xml and a run without the scan (exit 2: not caused by the scan).
- **C23**: tests/generator/, tests/results/, tests/official/: the generator, the results layout and the publication checks.
- **C24**: tests/workflows/test_release.py and test_workflows.py: the release workflow, the opkg index, the release notes, the attached script.
- Listed under a table above: C20, C30.

## What is needed

🧰 cells can not be tested with the test farm as it is; ❌ cells that name a need wait for it or for a decision. Can you help with one of these? See [testing.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing.md#where-help-is-welcome).

- **N3** (needed): A second GitHub account that is not on the list of trusted accounts. Only such an account can show for real that receiver-uploads does not merge a pull request of an account it does not trust. *1 cell on this page.*
- **N7** (needed): Cable and terrestrial tuners: a VU+ Zero 4K with DVB-C/T2, a DVB-C/T2 Dual Hybrid tuner for the Solo4K, a USB DVB-T2/C tuner and a DVB-T2 antenna. No test box has a cable or terrestrial tuner yet. *22 cells on this page, 37 on all pages.*
- **N11** (waiting for a decision): The first release. The release workflow (package, feed, attached scripts) only runs for a release; there has been none yet. *1 cell on this page.*
- **N12** (needed): A Windows PC with DVBViewer and TransEdit. The programs are closed source: only they can show how they read the .ini lists, also a line with FEC Auto, 9/10, circular polarization or APSK. *1 cell on this page.*
- **N13** (needed): A tuner for ATSC (8VSB) or QAM-B cable, for example a USB stick, with a signal or a modulator. atsc.xml was never read by a box with such a tuner; how the drivers name it in /proc/bus/nim_sockets is taken from the code of enigma2. *2 cells on this page.*
