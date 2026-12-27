# Neutrino scan lists

The transponders of this run for Neutrino (the Tuxbox-Project's gui-neutrino and forks such as neutrino-ddt and
neutrino-tangos), which reads its scan lists from `/var/tuxbox/config`:

- `satellites.xml`: copy to `/var/tuxbox/config/satellites.xml`.
- `cables.xml`: copy to `/var/tuxbox/config/cables.xml`.
- `cables/<country>.xml`: the providers of one country (`generic.xml`: the search lists), to use as `cables.xml`
  instead of the whole list.
- `terrestrial/<country>.xml`: one file per country (lower-case ISO country code, `generic.xml` for the lists meant
  for any country); copy the one of your country to `/var/tuxbox/config/terrestrial.xml`. A country with more than
  239 regions is split in parts (`<country>-1.xml`, `<country>-2.xml`): Neutrino can not tell more terrestrial
  entries in one file apart from cable entries.

Restart Neutrino (or the box) and scan. The values are those of Neutrino's own lists: cable and terrestrial values
are the enums of the Linux DVB API, frequencies in kHz. enigma2's "DVB-T or T2" is written as two lines (DVB-T and
DVB-T2), because Neutrino does not try both. Not in the format and left out: inversion, the country code, the T2MI
values of satellite transponders. Left out as well: satellite transponders that only the channel list HansSettings
knows (its licence, CC BY-NC 4.0, does not allow free reuse).
The format and every value: `docs/data/formats/neutrino.md` of the main branch.
Licence of these files: the same terms as the enigma2 lists (see the README of the main branch).
