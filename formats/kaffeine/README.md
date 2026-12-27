# Scan data for Kaffeine

The transponders of this run as `scanfile.dvb`, the one file in which [Kaffeine](https://apps.kde.org/kaffeine/) (2.0
and later) keeps its scan lists: a section per satellite (`dvb-s/<Name>-<position>E|W`), cable provider
(`dvb-c/<country>-<name>`) and terrestrial region (`dvb-t/<country>-<name>`), named as the files of `formats/dvbv5/`.

The file is in `kaffeine.tar.gz`.

Install: unpack the archive, close Kaffeine, keep a copy of your file, put this one at `~/.local/share/kaffeine/scanfile.dvb`, start Kaffeine
and choose your satellite, provider or region again in "Configure Television" (the names differ from those of Kaffeine's
own file).

- "Update Scan Data over Internet" in Kaffeine replaces the file with Kaffeine's own again; so does a newer version of
  Kaffeine whose own file has a later date.
- This file has no ATSC and ISDB-T sections (the Americas, Japan): keep Kaffeine's own file for those.

Not in Kaffeine's format, so left out: multistream and scrambled (PLS) satellite transponders, DVB-C annex C, DVB-T of
1.7 and 10 MHz (written as DVB-T2 only). T2MI has no field: the line tunes the outer stream. Also left out: satellite
transponders that only the channel list HansSettings knows (its licence, CC BY-NC 4.0, does not allow free reuse).
The format and every value: `docs/data/formats/kaffeine.md` of the main branch.
Licence of this file: GPL-2.0-or-later, the same terms as satellites.xml, cables.xml and terrestrial.xml (see the README
of the branch).
