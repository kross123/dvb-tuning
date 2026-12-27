# Transponder list for the Satlink ST-6986

## EXPERIMENTAL: read this first

- Tested on one Satlink ST-6986 with firmware 3.26 only. **Do not load it on another model.**
- **It replaces everything in the database of the meter:** all channels, all satellites and transponders, and all settings
  per satellite (LNB, DiSEqC, motor).
- Receivers and meters of other makes use the same kind of file, but with other record sizes. A file that looks the same can
  still be wrong for your model.
- **Make a backup of `User DB` first**, and keep it.
- In USB Upgrade choose only `User DB`. **Never choose `All Code` or `Maincode`.**
- **Keep the power and the USB stick connected** until it is done. The manual warns that the meter may not start again
  otherwise.
- You use it at your own risk. This project gives no guarantee.
- It is not made, checked or endorsed by Satlink.

`user_db.bin` has the Ku band satellites and transponders of this run for the satellite meter Satlink ST-6986. `satellites.txt` says
which satellites are in it, and which are not. `satlink.tar.gz` has all files in one download.

## Load it

1. Connect the meter to its power supply.
2. Put an empty USB stick (FAT32) in the meter. Make a backup: `Setting` > `USB Backup` > `User DB` > `Start`.
3. Copy that backup to your computer and keep it. It is your way back.
4. Check the [record sizes](https://github.com/kevinrossnl/dvb-tuning/blob/main/docs/users/satlink.md#check-your-backup) of your
   backup. They must be 68, 40 and 200. Other numbers? Stop: this file is not for your meter.
5. Put `user_db.bin` of this folder on the stick, with this name. Remove the backup from the stick, so that you can not mix them up.
6. Load it: `Setting` > `USB Upgrade` > `User DB`, choose the file, `Start`. Wait until it is done.

## After loading

- **DiSEqC is off for every satellite.** Is there more than one satellite on your cable? Then set the port of each one. Without
  it you get no signal, or that of another satellite.
- **The LNB is universal** (9750 and 10600 MHz) for every satellite. Change it when yours is another one. This is often so
  outside Europe.
- **There are no channels.** Scan a satellite or a transponder to get them.
- The motor is off, and there are no C band satellites and no DVB-T or DVB-C channels.

## Go back

Load your own backup in the same way: `USB Upgrade` > `User DB`. That does not work? `Factory Setting` in the menu resets all
settings and the database.

## What is in it

- At most 87 satellites and 1669 transponders: it is not known whether more fit. The satellites nearest to 10 degrees east come first.
- Left out: a symbol rate below 2000 or above 45000 kS/s, 32APSK, multistream, T2MI and scrambled (PLS) transponders.
- Also left out: transponders that only the channel list HansSettings knows. Its licence, CC BY-NC 4.0, does not allow free
  reuse.

The same steps with more help: `docs/users/satlink.md` of the main branch; the format: `docs/data/formats/satlink.md`. Licence of these files: GPL-2.0-or-later, the same terms as
satellites.xml (see the README of the branch).
