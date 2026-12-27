# Transponder lists for DVBViewer and TransEdit

The satellite transponders of this run as `.ini` transponder lists for the Windows program
[DVBViewer](https://www.dvbviewer.com) and its tool TransEdit, all in `dvbviewer.tar.gz` (Windows 11 opens it, or 7-Zip):

- `<number>.ini`: one file per orbital position, all bands together. The number is the position in tenths of a degree
  east; west counts on from 180 (`0192.ini` is 19.2E, `3592.ini` is 0.8W, `3300.ini` is 30.0W).

**DVBViewer:** copy the files you want to the `Transponders` folder in the configuration folder of DVBViewer (menu Info
or Help, "Configuration Folder") and start DVBViewer again; the list has the position and the satellites as its name in
the channel scan. A list has no LNB or DiSEqC values: DVBViewer then takes its defaults.

**ProgDVB:** not these files, use `satellites.xml`: copy `formats/enigma2/satellites.xml` of this branch to
`C:\ProgramData\ProgDVB\Transponders` and start ProgDVB again. Tested with ProgDVB 7.80.2 (without a tuner): it reads the
list of satellites from it, and it does not read `.ini` files in that folder.

Each line: frequency in MHz, polarization, symbol rate in kS/s, FEC, system, modulation. The format has no field for an
input stream or for physical layer scrambling, so multistream and scrambled transponders are left out. T2MI has no
field either: the line tunes the outer stream. Also left out: transponders that only the channel list HansSettings
knows (its licence, CC BY-NC 4.0, does not allow free reuse).
The format, its sources and what is not certain: `docs/data/formats/dvbviewer.md` of the main branch.
Licence of these files: GPL-2.0-or-later, the same terms as satellites.xml (see the README of the branch).
