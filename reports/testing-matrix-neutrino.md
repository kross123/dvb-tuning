# Test matrix: Neutrino, shells and downloaders

Made from [testing-matrix.json](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-matrix.json). How the tests are done: [testing-register.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-register.md). Can you help? [testing.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing.md). All tables: [testing-matrix.md](testing-matrix.md); [enigma2 plugin](testing-matrix-enigma2.md), [tuners and command line](testing-matrix-receivers.md), [receiver models](testing-matrix-models.md), [channel-lists-update.sh and the lite plugin](testing-matrix-scripts.md), [formats and workflows](testing-matrix-formats.md), [lists per country and per position](testing-matrix-lists.md), [lists per country, Neutrino and VDR](testing-matrix-lists-clients.md).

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

**This page: 91 combinations: ✅ 0, ❔ 3, 🕓 17, 📦 0, 📦🕓 13, 🧪 29, ⚠️ 1, 🧰 0, ❌ 24, n/a 4**; all pages: 964 combinations: ✅ 0, ❔ 23, 🕓 237, 📦 0, 📦🕓 228, 🧪 194, ⚠️ 1, 🧰 21, ❌ 204, n/a 56 (state of 2026-12-23).

## Neutrino: function × image

The lists of `formats/neutrino/` and the client of `clients/neutrino/` (script and Lua menu). Neutrino loads cables.xml and terrestrial.xml only with a cable or terrestrial tuner. Neutrino-HD has no column of its own: it counts as covered by the Tuxbox column (the same gui-neutrino code; the project is quiet since 2023 and builds for no VU+ box); the NI-Neutrino column includes a Coolstream box (Trinity Duo). The forks run as own builds for the VU+ Solo4K and Zero 4K.

| Function | CI | NI-Neutrino | neutrino-tangos | neutrino-ddt | gui-neutrino (Tuxbox, also for Neutrino-HD) |
| --- | :---: | :---: | :---: | :---: | :---: |
| satellites.xml loaded by Neutrino | 🧪 C21 | ❔ B9 B88 | ❌ | ❌ | ❌ |
| cables.xml loaded | 🧪 C21 | ❌ N7 | ❌ N7 | ❌ N7 | ❌ N7 |
| terrestrial.xml loaded | 🧪 C21 | ❌ N7 | ❌ N7 | ❌ N7 | ❌ N7 |
| Transponder scan with our list | 🧪 C21 | ❔ B9 B88 | ❌ | ❌ | ❌ |
| Script: install, unchanged | 🧪 C18 | 🕓 B24 B36 B89 | 🕓 B48 | 🕓 B47 | 🕓 B49 |
| Script: previous, original | 🧪 C18 | 🕓 B24 B36 B89 | 🕓 B48 | 🕓 B47 | 🕓 B49 |
| Reload with pzapit -c | 🧪 C18 | 🕓 B24 B89 | 🕓 B48 | 🕓 B47 | ❌ |
| -R restart (/control/restart) | 🧪 C18 | 🕓 B36 | ❌ | n/a | ❌ |
| Lua menu | 🧪 C18 | 🕓 B24 B89 | ❌ | ❌ | ❌ |
| cron (busybox crond) | 🧪 C18 | 🕓 B24 | 🕓 B48 | ⚠️ K1 R26 B47 | 📦🕓 R27 |
| Download from the default source | 🧪 C18 | ❌ N10 | ❌ N10 | ❌ N10 | ❌ N10 |

55 combinations: ✅ 0, ❔ 2, 🕓 15, 📦 0, 📦🕓 1, 🧪 11, ⚠️ 1, 🧰 0, ❌ 24, n/a 1.

- **B9**: 2026-12-19, VU+ Solo4K, NI-Neutrino nightly (2026.12) in a multiboot slot, DVB-S2 FBC: satellites.xml of formats/neutrino loaded (210 positions); transponder scan of 19.2E: 94 of 94 transponders, 1033 services; zapping works; `pzapit -c` only adds to the loaded list. *Version not known.*
- **B24**: 2026-12-19, VU+ Solo4K, NI-Neutrino nightly, BusyBox ash without the command built-in and BusyBox head without -c, channel-lists-update-neutrino.sh and the Lua menu of main 04baf9cbb (after the fix for both, which stopped the script before): status, install with a local copy, unchanged, -o cables (installed with a note: no cable tuner), previous twice (undo), original (md5 back), pzapit -c after each change, cron and uncron with the marker, a list that differs only in its File created line is unchanged; the Lua menu shows "Lists updated."; with main 47a59c747c status shows the cron job. -R (/control/restart): see B36. *Version `04baf9cbb7`.*
- **B36**: 2026-12-19, VU+ Solo4K, NI-Neutrino nightly, Neutrino client of main 47a59c747c (the same as on main) with a local copy of the lists: -R restart restarts Neutrino (/control/restart) after an install and after original, not when unchanged. *Version `47a59c747c`.*
- **B47**: 2026-12-20, VU+ Solo4K, neutrino-ddt (own build, DDT-Neutrino 4.0.0) in slot 4 (rootfs1 and kernel1 of the multiboot zip; no ssh, so a one-time script at the start): channel-lists-update-neutrino.sh of 18546fc2 from /var/tuxbox/plugins with a local copy of formats/neutrino: status, dry run, -c nl -o all installed (no sha256sum or openssl: "SHA256SUMS not checked: only the content was checked"), zapit read them again (pzapit -c), unchanged, countries, previous twice, original (md5 of the three image lists as before); cron ends with "could not write the crontab" (no /var/spool/cron/crontabs, crond not started: K1 confirmed on the box). *Version `18546fc22a`.*
- **B48**: 2026-12-20, VU+ Solo4K, neutrino-tangos (own build, NI [tc] 2026.12) in slot 4 (rootfs1 and kernel1 of the multiboot zip, dropbear): channel-lists-update-neutrino.sh of 18546fc2 from /var/tuxbox/plugins with a local copy of formats/neutrino: status, -c nl -o all installed, every list checked against SHA256SUMS with openssl (no sha256sum), pzapit -c, unchanged, countries gb, previous twice, original (md5 of the three image lists as before), cron and uncron with the marker ("busybox crond must run for it"). The Lua menu not opened (first-start wizard of Neutrino). *Version `18546fc22a`.*
- **B49**: 2026-12-20, VU+ Solo4K, gui-neutrino of Tuxbox (own build, Tuxbox-OS 4.0.35, systemd) in slot 4: does not start in the kexec slot, neither with its own kernel nor with the kernel of OpenATV 7.6 (no network, nothing written; two power resets). The client in a chroot of that rootfs on the box (BusyBox 1.35, bash as sh, sha256sum, openssl, curl): the lists of this image are in /etc/neutrino/config, not /var/tuxbox/config (bug, fixed in 45c318e1); with -d /etc/neutrino/config: -c nl -o all installed, unchanged, previous, original (md5 as before). Not loaded by Neutrino. Covers Neutrino-HD. *Version `18546fc22a`.*
- **B88**: 2026-12-23, Coolstream Trinity Duo (kronos_v2, DVB-S2, AVL6211, not FBC), NI-Neutrino nightly 2025-04-13, DiSEqC 1.0 with four positions: satellites.xml of formats/neutrino loaded (210 positions); transponder scan by the menu, NIT off: 13.0E 72 of 77 locked, 1272 services; 19.2E 88 of 94, 1083; 23.5E 25 of 25, 665; 28.2E 48 of 56, 602 (no 16APSK with this tuner). *Version `82644520eb`.*
- **B89**: 2026-12-23, Coolstream Trinity Duo, NI-Neutrino nightly 2025-04-13 (BusyBox ash, no sha256sum or openssl: checksums with Lua, no nim_sockets): channel-lists-update-neutrino.sh with a local copy and with -u from a web server: three lists replaced together, unchanged, previous twice, original (md5 of the image lists), a wrong checksum and a rename that fails change nothing, a tmpfs without room for all: one at a time and exit code 1, leftovers of a cut-off run tidied; the Lua menu (update, countries, a country chosen, settings, the error without a source); LISTS=satellites installed only satellites.xml, pzapit -c, then the satellites set up (four positions) stayed after a stop of Neutrino and a reboot, with lock on each. *Version `3e1dacbd9a`.*
- **C18**: tests/clients/neutrino/test_neutrino_update.py: a fake results folder and fake Neutrino programs, run with sh, dash and BusyBox sh; the Lua menu against stand-ins.
- **C21**: tests/formats/test_neutrino.py (golden files in tests/data/neutrino/) and scripts/results/export_format.py --check neutrino.
- **K1**: neutrino-ddt (own build for the VU+ Solo4K and Zero 4K): `crontab` is there, but nothing starts crond and /var/spool/cron/crontabs is missing (R26 in the rootfs container, B47 on the Solo4K). The client only reports it; since e6df19cf `cron` says "cron is not available on this image: crontab can not write its folder (...); crond is not set up" (exit code 1), seen in the rootfs run of 3a49a1ca on DDT and OpenPLi 7.3; a box test of that message follows.
- **R26**: 2026-12-22, neutrino-ddt (DDT-Neutrino 4.0.0, own build) (images for the VU+ Solo4K, VU+ Zero 4K) in a container of the image rootfs (QEMU arm), with a local export that has cables/<country>.xml: -c nl,de, -C nl,de, -P auto and -P 5W-20E give the same bytes as on a PC; -c auto takes the country of terrestrialName and cableName in scan.conf (no time zone set in the rootfs); the image's neutrino has the names of these settings; install, previous, original, cron and the downloaders as before. Neutrino itself does not run there. *Version `5a8628bacf`.*
- **R27**: 2026-12-22, Tuxbox-Neutrino (Tuxbox-OS 4.0.35, own build) (images for the VU+ Solo4K, VU+ Zero 4K) in a container of the image rootfs (QEMU arm), with a local export that has cables/<country>.xml: -c nl,de, -C nl,de, -P auto and -P 5W-20E give the same bytes as on a PC; -c auto takes the country of terrestrialName and cableName in scan.conf (Europe/Berlin in the rootfs gives de); the image's neutrino has the names of these settings; install, previous, original, cron and the downloaders as before. Neutrino itself does not run there. *Version `5a8628bacf`.*

## Scripts: shell and downloader

Both shell scripts must run with the tools of a bare image. "BusyBox sh without command, head -c" is the BusyBox build of NI-Neutrino and of OpenPLi 9.2 (head). dash stands for the `sh` of Debian-like PCs (TVHeadend or VDR hosts). So dash on a receiver and that BusyBox on a VDR machine do not apply (n/a): receiver images have no dash, VDR hosts are PCs with a full BusyBox or none.

| Script, where | GNU wget | curl | BusyBox wget (-k) | BusyBox sh | BusyBox sh without command, head -c | dash |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| channel-lists-update.sh, CI | 🧪 C25 | 🧪 C25 | 🧪 C25 | 🧪 C17 | 🧪 C27 | 🧪 C17 |
| channel-lists-update.sh, box | 📦🕓 R2 R4 R5 R6 R7 R12 R15 | 📦🕓 R7 | ❔ B12 B23 B33 | 📦🕓 R2 R4 R5 R6 R7 R8 R9 R10 R11 R12 R15 R16 | 🕓 B23 | n/a |
| Neutrino script, CI | 🧪 C25 | 🧪 C25 | 🧪 C25 | 🧪 C18 | 🧪 C27 | 🧪 C18 |
| Neutrino script, box | 📦🕓 R24 R25 R27 | 📦🕓 R24 R25 R26 R27 | 📦🕓 R26 R27 | 📦🕓 R24 R25 R26 R27 | 🕓 B24 | n/a |
| VDR script, CI | 🧪 C31 | 🧪 C31 | 🧪 C31 | 🧪 C31 | 🧪 C27 | 🧪 C31 |
| VDR script, VDR machine | 📦🕓 RV2 | 📦🕓 RV2 | 📦🕓 RV2 | 📦🕓 RV2 | n/a | 📦🕓 RV2 |

36 combinations: ✅ 0, ❔ 1, 🕓 2, 📦 0, 📦🕓 12, 🧪 18, ⚠️ 0, 🧰 0, ❌ 0, n/a 3.

- **B12**: 2026-12-19, OpenPLi 9.2 on a VU+ Solo4K: with BusyBox wget and no curl, channel-lists-update.sh refuses the download without -k, as it should. *Version not known.*
- **B23**: 2026-12-19, VU+ Solo4K, OpenPLi 9.2, bash with BusyBox head (no -c) and BusyBox wget 1.33 without curl, channel-lists-update.sh of main 04baf9cbb (after the fix for head -c, which stopped the script before): status, -n, install with a local copy (-s), unchanged, -l all, restore, cron and uncron; with -k the three lists downloaded by BusyBox wget from a local web server, without -k the download is refused once, as it should. Again with main 47a59c747c: -k says once that it downloads without a certificate check. *Version `04baf9cbb7`.*
- **B33**: 2026-12-19, VU+ Solo4K, original Vu+ image (OI 3.0, build 20230613, Python 2.7, BusyBox wget 1.23, no curl), channel-lists-update.sh of main 47a59c747c: status (the lists go to /etc/tuxbox), -n, install with a local copy (-s) without -f, unchanged, -l all (cables.xml and terrestrial.xml without a tuner, with a note), cron and uncron (under another file name, the plugin's cron line stays, the second uncron removes nothing), restore (md5 back); without -k the download is refused, with -k the three lists come from a local web server through BusyBox wget, unchanged on the second run. Whether enigma2 reads the list was not checked. The lite plugin was not tested on this image: it hung at its second start. *Version `47a59c747c`.*
- **C17**: tests/clients/shell/test_update_script.py: every route (OE-A, VTi, DreamOS, other) in a fake file system, run with sh, dash and BusyBox sh.
- **C25**: tests/clients/shell/test_update_script.py and tests/clients/neutrino/test_neutrino_update.py with fake programs in PATH; one try per file and a time limit per download (timeout in both BusyBox forms, and a real GNU wget against a local server that never answers), the CA bundle of the image given to curl and GNU wget, and a closed pipe that ends the run without a word on stderr.
- **C27**: tests/clients/shell/test_update_script.py, tests/clients/neutrino/test_neutrino_update.py (since 2026-12-19) and tests/clients/vdr/test_vdr_update.py (since 2026-12-20): a head that refuses -c and a shell without the command built-in, with the nim_sockets and version files of NI-Neutrino and OpenPLi 9.2 (tests/data/receivers/).
- **C31**: tests/clients/vdr/test_vdr_update.py: channel-lists-update-vdr.sh with sh, dash and BusyBox sh against a local results folder and file:// downloads with curl, a fake systemctl; -u with GNU wget (tries once) and with BusyBox wget (refused without -k) through a fake wget.
- **RV2**: 2026-12-22, a VDR host in a container: Debian 13 with VDR 2.6.9 (no tuner, SAT>IP off), GNU wget 1.25.0, curl 8.14.1, BusyBox 1.37.0 and dash: a cable file and a services group installed over http with every downloader and shell (VDR stopped and started, unchanged on the second run, restore); install --country nl over http puts 288 channels in channels.conf and VDR has every one (SVDRP LSTC), unchanged with BusyBox sh; --country auto gives nl for Europe/Amsterdam. *Version `5a8628bacf`.*
- **R2**: 2026-12-20, Egami 11.0-r1 (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 47 checks passed *Version `f829c8ff27`.*
- **R4**: 2026-12-20, OpenATV 6.4 (Python 2.7) (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 29 checks passed *Version `f829c8ff27`.*
- **R5**: 2026-12-20, OpenATV 7.6.0 (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 47 checks passed *Version `f829c8ff27`.*
- **R6**: 2026-12-20, OpenATV 8.0.1 (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 47 checks passed *Version `f829c8ff27`.*
- **R7**: 2026-12-20, OpenBH 6.0.006 (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 48 checks passed *Version `f829c8ff27`.*
- **R8**: 2026-12-20, OpenPLi 10.0 (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 2 checks passed *Version `f829c8ff27`.*
- **R9**: 2026-12-20, OpenPLi 7.3 (Python 2.7) (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 28 checks passed *Version `f829c8ff27`.*
- **R10**: 2026-12-20, OpenPLi 8.3 (Python 2.7) (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 29 checks passed *Version `f829c8ff27`.*
- **R11**: 2026-12-20, OpenPLi 9.2 (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 47 checks passed *Version `f829c8ff27`.*
- **R12**: 2026-12-20, OpenViX 6.9.009 (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 47 checks passed *Version `f829c8ff27`.*
- **R15**: 2026-12-20, VTi 16.0.0 (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 28 checks passed *Version `f829c8ff27`.*
- **R16**: 2026-12-20, Original Vu+ image (OI 3.0, 2023-06-13) (VU+ Solo4K and Zero 4K images) in the image rootfs (QEMU arm): 29 checks passed *Version `f829c8ff27`.*
- **R24**: 2026-12-22, NI-Neutrino nightly 2026.12.152 (images for the VU+ Solo4K, VU+ Zero 4K) in a container of the image rootfs (QEMU arm), with a local export that has cables/<country>.xml: -c nl,de, -C nl,de, -P auto and -P 5W-20E give the same bytes as on a PC; -c auto takes the country of terrestrialName and cableName in scan.conf (the time zone is CET: no country from it); the image's neutrino has the names of these settings; install, previous, original, cron and the downloaders as before. Neutrino itself does not run there. *Version `5a8628bacf`.*
- **R25**: 2026-12-22, neutrino-tangos (tc-buildsystem, own build) (images for the VU+ Solo4K, VU+ Zero 4K) in a container of the image rootfs (QEMU arm), with a local export that has cables/<country>.xml: -c nl,de, -C nl,de, -P auto and -P 5W-20E give the same bytes as on a PC; -c auto takes the country of terrestrialName and cableName in scan.conf (the time zone is CET: no country from it); the image's neutrino has the names of these settings; install, previous, original, cron and the downloaders as before. Neutrino itself does not run there. *Version `5a8628bacf`.*
- Listed under a table above: B24, C18, R26, R27.

## What is needed

🧰 cells can not be tested with the test farm as it is; ❌ cells that name a need wait for it or for a decision. Can you help with one of these? See [testing.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing.md#where-help-is-welcome).

- **N7** (needed): Cable and terrestrial tuners: a VU+ Zero 4K with DVB-C/T2, a DVB-C/T2 Dual Hybrid tuner for the Solo4K, a USB DVB-T2/C tuner and a DVB-T2 antenna. No test box has a cable or terrestrial tuner yet. *8 cells on this page, 37 on all pages.*
- **N10** (waiting for a decision): The repository public. The default source (the results branch on GitHub) can only be downloaded without a token once the repository is public; until then the tests use a local copy (`-s`, a local web server). *4 cells on this page, 12 on all pages.*
