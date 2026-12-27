# What is tested: the full tables

Made from [testing-matrix.json](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-matrix.json) (state of 2026-12-23). The short version, and how to help: [testing.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing.md).

Of the 908 combinations of a function with an image, tuner, receiver or program, 261 ran on a real receiver or in a real run: 0 with the code of today, 237 with older code, 23 with a version that was not written down and 1 with a known problem. Another 228 ran only in a container of the image (228 with older or unknown code), 194 only in automated tests, and 225 not at all.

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

| Part | Combinations | ✅ | ❔ | 🕓 | 📦 | 📦🕓 | 🧪 | ⚠️ | 🧰 | ❌ | n/a |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Plugin for enigma2: function × image](testing-matrix-enigma2.md#plugin-for-enigma2-function--image) | 203 | 0 | 5 | 57 | 0 | 29 | 29 | 0 | 0 | 83 | 0 |
| [Plugin for enigma2: function × tuner and reception](testing-matrix-receivers.md#plugin-for-enigma2-function--tuner-and-reception) | 54 | 0 | 2 | 5 | 0 | 0 | 34 | 0 | 0 | 2 | 11 |
| [Command line channel-lists-update: option × image](testing-matrix-receivers.md#command-line-channel-lists-update-option--image) | 56 | 0 | 1 | 21 | 0 | 26 | 8 | 0 | 0 | 0 | 0 |
| [Receivers: receiver model × part](testing-matrix-models.md#receivers-receiver-model--part) | 21 | 0 | 2 | 5 | 0 | 2 | 0 | 0 | 1 | 6 | 5 |
| [Update-only script channel-lists-update.sh: function × image](testing-matrix-scripts.md#update-only-script-channel-lists-updatesh-function--image) | 130 | 0 | 0 | 58 | 0 | 30 | 13 | 0 | 12 | 17 | 0 |
| [Channel Lists Update Lite (a menu around the script): function × image](testing-matrix-scripts.md#channel-lists-update-lite-a-menu-around-the-script-function--image) | 100 | 0 | 0 | 14 | 0 | 52 | 10 | 0 | 0 | 7 | 17 |
| [Neutrino: function × image](testing-matrix-neutrino.md#neutrino-function--image) | 55 | 0 | 2 | 15 | 0 | 1 | 11 | 1 | 0 | 24 | 1 |
| [Scripts: shell and downloader](testing-matrix-neutrino.md#scripts-shell-and-downloader) | 36 | 0 | 1 | 2 | 0 | 12 | 18 | 0 | 0 | 0 | 3 |
| [Formats: program × list](testing-matrix-formats.md#formats-program--list) | 81 | 0 | 2 | 5 | 0 | 0 | 30 | 0 | 2 | 27 | 15 |
| [Workflows on GitHub](testing-matrix-formats.md#workflows-on-github) | 20 | 0 | 8 | 0 | 0 | 0 | 10 | 0 | 1 | 1 | 0 |
| [Lists per country and position in the plugin: function × image](testing-matrix-lists.md#lists-per-country-and-position-in-the-plugin-function--image) | 98 | 0 | 0 | 31 | 0 | 25 | 14 | 0 | 0 | 28 | 0 |
| [Lists per country and position in channel-lists-update.sh and the lite plugin: function × image](testing-matrix-lists.md#lists-per-country-and-position-in-channel-lists-updatesh-and-the-lite-plugin-function--image) | 80 | 0 | 0 | 23 | 0 | 33 | 8 | 0 | 5 | 7 | 4 |
| [Countries and satellites in the Neutrino client: function × image](testing-matrix-lists-clients.md#countries-and-satellites-in-the-neutrino-client-function--image) | 20 | 0 | 0 | 0 | 0 | 16 | 4 | 0 | 0 | 0 | 0 |
| [Files per country in the VDR client](testing-matrix-lists-clients.md#files-per-country-in-the-vdr-client) | 4 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 |
| [Lists per country and position on the results branch](testing-matrix-lists.md#lists-per-country-and-position-on-the-results-branch) | 6 | 0 | 0 | 1 | 0 | 0 | 3 | 0 | 0 | 2 | 0 |
| **All** | **964** | **0** | **23** | **237** | **0** | **228** | **194** | **1** | **21** | **204** | **56** |

What the test farm needs for the 🧰 cells and some ❌ cells:

| What | Cells that wait for it | Name in the full tables |
|---|---:|---|
| A Dreambox with DreamOS (OE 2.5/2.6 with dpkg), for example a DM900, DM920 or DM7080 | 18 | N1 |
| A second GitHub account that is not on the list of trusted accounts | 1 | N3 |
| A dish on a DiSEqC 1.2/USALS motor (positioner), with its own cable to a test box | 6 | N4 |
| Unicable/JESS: an LNB or a multiswitch with Unicable (EN 50494) or JESS (EN 50607) | 6 | N5 |
| A position with multistream/PLS and T2MI transponders (9.0E or 39.0E): an extra LNB on the multi-LNB dish, holders and cable | 12 | N6 |
| Cable and terrestrial tuners: a VU+ Zero 4K with DVB-C/T2, a DVB-C/T2 Dual Hybrid tuner for the Solo4K, a USB DVB-T2/C tuner and a DVB-T2 antenna | 37 | N7 |
| A Dreambox clone (DM800se, MIPS, DVB-S2 not FBC) | 2 | N8 |
| The repository public (waiting for a decision) | 12 | N10 |
| The first release (waiting for a decision) | 1 | N11 |
| A Windows PC with DVBViewer and TransEdit | 1 | N12 |
| A tuner for ATSC (8VSB) or QAM-B cable, for example a USB stick, with a signal or a modulator | 2 | N13 |
| A satellite tuner that receives 16APSK/32APSK (DVB-S2X), in an enigma2 box or as a SAT>IP server | - | N-APSK |

Performance on real receivers (not counted here): [testing-matrix-performance.md](testing-matrix-performance.md), 0 of 32 values measured.
