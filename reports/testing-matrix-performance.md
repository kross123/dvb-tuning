# Performance on real receivers

Made from [testing-matrix.json](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-matrix.json). All tables: [testing-matrix.md](testing-matrix.md). How the tests are done: [testing-register.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/testing-register.md). The budgets of the automated tests: [performance.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/performance.md).

How heavy an update of the lists is on a receiver: the update of all three lists (satellites.xml, cables.xml, terrestrial.xml) from a local copy of the results, with the shell script and with the command line of the plugin, its peak memory and CPU time, what the plugin adds to the memory of enigma2, how much longer enigma2 takes to start with our satellites.xml than with the image's, and the free flash. Measured by the performance suite of the maintainers' test farm (median of 3 runs, one receiver at a time, nothing else running); a value is entered from a reviewed run, with its evidence and the commit it measured. The automated tests check budgets of their own on a fixed basis ([performance.md](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/maintainers/performance.md)).

- a number: measured, with its evidence (listed below the tables)
- ⚠️: measured, past the limit of its receiver model
- ❌: not measured yet

## Measured values

| Receiver | Image | Update, script (s) | Update, plugin CLI (s) | Peak memory, script (MB) | Peak memory, CLI (MB) | CPU time, CLI (s) | enigma2 memory of the plugin (MB) | enigma2 start, our list (s) | Free flash (MB) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| VU+ Solo4K | OpenATV 8.0 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| VU+ Solo4K | OpenATV 7.6 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| VU+ Solo4K | OpenPLi 9.2 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| VU+ Solo4K | OpenViX 6.9 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

0 of 32 values measured.

## Limits per receiver model

A limit is what a receiver of that model should manage with room to spare; a value past it is ⚠️ and needs a look before a release. The limits of the VU+ Solo4K are first estimates from the measurements on a desktop and the hardware of the box (ARM, 2 cores); they are set again after the first measurements on the box.

| Receiver | Update, script (s) | Update, plugin CLI (s) | Peak memory, script (MB) | Peak memory, CLI (MB) | CPU time, CLI (s) | enigma2 memory of the plugin (MB) | enigma2 start, our list (s) | Free flash (MB) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| VU+ Solo4K | ≤ 30 | ≤ 60 | ≤ 32 | ≤ 96 | ≤ 45 | ≤ 30 | ≤ 5 | ≥ 50 |

## Metrics

- **Update, script** (s, lower is better): the shell script installs the three lists into an empty folder on the flash: copy, checksums, checks, writing.
- **Update, plugin CLI** (s, lower is better): the same with the command line of the plugin, Python start and import included.
- **Peak memory, script** (MB, lower is better): the largest process of the script's process tree (ru_maxrss).
- **Peak memory, CLI** (MB, lower is better): VmHWM of the CLI process at the end of the update.
- **CPU time, CLI** (s, lower is better): user and system time of the CLI update (what it takes away from enigma2 and a recording).
- **enigma2 memory of the plugin** (MB, lower is better): RSS of enigma2 20 s after a start with the plugin minus the same without it.
- **enigma2 start, our list** (s, lower is better): start time of enigma2 (until the web interface answers) with our satellites.xml minus with the image's.
- **Free flash** (MB, higher is better): free space on the flash file system of /etc/enigma2 after the update.
