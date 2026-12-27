# Test matrix: lists per country, Neutrino and VDR

Made from [testing-matrix.json](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-matrix.json). How the tests are done: [testing-register.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-register.md). Can you help? [testing.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing.md). All tables: [testing-matrix.md](testing-matrix.md); [enigma2 plugin](testing-matrix-enigma2.md), [tuners and command line](testing-matrix-receivers.md), [receiver models](testing-matrix-models.md), [channel-lists-update.sh and the lite plugin](testing-matrix-scripts.md), [Neutrino, shells and downloaders](testing-matrix-neutrino.md), [formats and workflows](testing-matrix-formats.md), [lists per country and per position](testing-matrix-lists.md).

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

**This page: 24 combinations: ✅ 0, ❔ 0, 🕓 0, 📦 0, 📦🕓 18, 🧪 6, ⚠️ 0, 🧰 0, ❌ 0, n/a 0**; all pages: 964 combinations: ✅ 0, ❔ 23, 🕓 237, 📦 0, 📦🕓 228, 🧪 194, ⚠️ 1, 🧰 21, ❌ 204, n/a 56 (state of 2026-12-23).

## Countries and satellites in the Neutrino client: function × image

The options -c, -C and -P of channel-lists-update-neutrino.sh ([neutrino.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/users/neutrino.md#country-and-parts)). Not tested yet: a list of several countries loaded by a running Neutrino (it needs a cable or terrestrial tuner).

| Function | CI | NI-Neutrino | neutrino-tangos | neutrino-ddt | gui-neutrino (Tuxbox) |
| --- | :---: | :---: | :---: | :---: | :---: |
| -c nl,de: several countries in one terrestrial.xml | 🧪 C18 | 📦🕓 R24 | 📦🕓 R25 | 📦🕓 R26 | 📦🕓 R27 |
| -c auto: the country of the scan settings, else of the time zone | 🧪 C18 | 📦🕓 R24 | 📦🕓 R25 | 📦🕓 R26 | 📦🕓 R27 |
| -C: the cable providers of the chosen countries | 🧪 C18 | 📦🕓 R24 | 📦🕓 R25 | 📦🕓 R26 | 📦🕓 R27 |
| -P: satellites by position, those set up in Neutrino always | 🧪 C18 | 📦🕓 R24 | 📦🕓 R25 | 📦🕓 R26 | 📦🕓 R27 |

20 combinations: ✅ 0, ❔ 0, 🕓 0, 📦 0, 📦🕓 16, 🧪 4, ⚠️ 0, 🧰 0, ❌ 0, n/a 0.

- **C18**: tests/clients/neutrino/test_neutrino_update.py: a fake results folder and fake Neutrino programs, run with sh, dash and BusyBox sh; the Lua menu against stand-ins.
- **R24**: 2026-12-22, NI-Neutrino nightly 2026.12.152 (images for the VU+ Solo4K, VU+ Zero 4K) in a container of the image rootfs (QEMU arm), with a local export that has cables/<country>.xml: -c nl,de, -C nl,de, -P auto and -P 5W-20E give the same bytes as on a PC; -c auto takes the country of terrestrialName and cableName in scan.conf (the time zone is CET: no country from it); the image's neutrino has the names of these settings; install, previous, original, cron and the downloaders as before. Neutrino itself does not run there. *Version `5a8628bacf`.*
- **R25**: 2026-12-22, neutrino-tangos (tc-buildsystem, own build) (images for the VU+ Solo4K, VU+ Zero 4K) in a container of the image rootfs (QEMU arm), with a local export that has cables/<country>.xml: -c nl,de, -C nl,de, -P auto and -P 5W-20E give the same bytes as on a PC; -c auto takes the country of terrestrialName and cableName in scan.conf (the time zone is CET: no country from it); the image's neutrino has the names of these settings; install, previous, original, cron and the downloaders as before. Neutrino itself does not run there. *Version `5a8628bacf`.*
- **R26**: 2026-12-22, neutrino-ddt (DDT-Neutrino 4.0.0, own build) (images for the VU+ Solo4K, VU+ Zero 4K) in a container of the image rootfs (QEMU arm), with a local export that has cables/<country>.xml: -c nl,de, -C nl,de, -P auto and -P 5W-20E give the same bytes as on a PC; -c auto takes the country of terrestrialName and cableName in scan.conf (no time zone set in the rootfs); the image's neutrino has the names of these settings; install, previous, original, cron and the downloaders as before. Neutrino itself does not run there. *Version `5a8628bacf`.*
- **R27**: 2026-12-22, Tuxbox-Neutrino (Tuxbox-OS 4.0.35, own build) (images for the VU+ Solo4K, VU+ Zero 4K) in a container of the image rootfs (QEMU arm), with a local export that has cables/<country>.xml: -c nl,de, -C nl,de, -P auto and -P 5W-20E give the same bytes as on a PC; -c auto takes the country of terrestrialName and cableName in scan.conf (Europe/Berlin in the rootfs gives de); the image's neutrino has the names of these settings; install, previous, original, cron and the downloaders as before. Neutrino itself does not run there. *Version `5a8628bacf`.*

## Files per country in the VDR client

The option --country of channel-lists-update-vdr.sh.

| Function | CI | VDR machine |
| --- | :---: | :---: |
| install --country: every file of a country, a channel ID once | 🧪 C31 | 📦🕓 RV2 |
| --country auto: the country of the time zone | 🧪 C31 | 📦🕓 RV2 |

4 combinations: ✅ 0, ❔ 0, 🕓 0, 📦 0, 📦🕓 2, 🧪 2, ⚠️ 0, 🧰 0, ❌ 0, n/a 0.

- **C31**: tests/clients/vdr/test_vdr_update.py: channel-lists-update-vdr.sh with sh, dash and BusyBox sh against a local results folder and file:// downloads with curl, a fake systemctl; -u with GNU wget (tries once) and with BusyBox wget (refused without -k) through a fake wget.
- **RV2**: 2026-12-22, a VDR host in a container: Debian 13 with VDR 2.6.9 (no tuner, SAT>IP off), GNU wget 1.25.0, curl 8.14.1, BusyBox 1.37.0 and dash: a cable file and a services group installed over http with every downloader and shell (VDR stopped and started, unchanged on the second run, restore); install --country nl over http puts 288 channels in channels.conf and VDR has every one (SVDRP LSTC), unchanged with BusyBox sh; --country auto gives nl for Europe/Amsterdam. *Version `5a8628bacf`.*

## What is needed

No cell on this page waits for hardware or a decision.
