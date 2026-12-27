# VDR channels.conf files

The transponders of this run as `channels.conf` lines for [VDR](https://www.tvdr.de) (2.4 and later), for a local
DVB card or a SAT>IP server (vdr-plugin-satip):

- `dvb-s/<Name>-<position>E|W.conf`: one file per satellite entry (DVB-S frequency in MHz, source `S19.2E`).
- `dvb-c/<country>-<name>.conf`: one file per cable provider (source `C`, frequency in kHz).
- `dvb-t/<country>-<name>.conf`: one file per terrestrial region (source `T`, frequency in kHz; "DVB-T or T2" as two
  lines, `S0` and `S1`).
- `vdr.tar.gz`: all of them in one download; `SHA256SUMS`: the checksum of every file of this folder.

Every file starts with a group line (`:<name>`) followed by one *transponder line* per transponder: a channel named
after its frequency, with the tuning values and NID 0, TID 0, a SID made from the stream (1; 1 + the input stream of
a DVB-S2 multistream transponder; 257 + the PLP of DVB-T2), no PIDs: the same transponder has the same channel ID in
every file, so VDR keeps one line when you put several files together. VDR tunes
these lines (also in its EPG scan), reads the SDT and NIT and adds the real channels and new transponders itself with
the setup "Update channels" on 4 or 5 (5 is VDR's default). Real channels with names and service IDs, where a source
reports them: `services/<type>/<group>/channels.conf` of this branch.

Stop VDR before you change `channels.conf` (VDR writes its own copy back when it ends), append the file(s) you want
or replace the file, start VDR. `clients/vdr/` of the main branch has a script that does this with a backup.
Not in VDR's format and left out: satellite transponders with physical layer scrambling (VDR has no PLS parameter),
DVB-C annex C and the T2MI values; satellite transponders that only the channel list HansSettings knows (its licence,
CC BY-NC 4.0, does not allow free reuse).
The format and every value: `docs/data/formats/vdr.md` of the main branch.
Licence of these files: the same terms as the enigma2 lists (see the README of the main branch).
