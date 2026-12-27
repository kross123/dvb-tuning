# Transponder lists for the Satlook Micro

## EXPERIMENTAL: read this first

- **For the Satlook Micro+, Micro G2 and Micro HD of Emitor only.** Emitor describes one file for these three. Tested on
  one Micro G2 with firmware smG2HD-125-EU: the list loads and comes back the same, and the meter found
  Astra 19.2E and 28.2E with it. No other model was tried.
- **It does not fit the Satlook Lite, the Satlook Digital NIT, the Satlook Color HD or a Combolook.** The Satlook Micro HD Color is
  not known.
- **It replaces all 100 transponders and the 5 EasyFind profiles of the meter.** So make a backup first, and keep it.
- Use a full battery or the charger, and do not pull out the cable while it sends.
- You use it at your own risk. This project gives no guarantee.
- It is not made, checked or endorsed by Emitor.

## Which file

The meter has room for 100 transponders, so there is one file per part of the world. Take the one for the place where you stand.

| File | For | Orbital positions | Bands |
|---|---|---|---|
| `europe.smd` | Europe | 30.0W to 45.0E | Ku |
| `middle-east-africa.smd` | Middle East and Africa | 30.0W to 75.0E | Ku and C |
| `asia-pacific.smd` | Asia and the Pacific | 45.0E to 180.0E | Ku and C |
| `americas.smd` | North and South America | 140.0W to 30.0W | Ku and C |

`satellites.txt` says what is in every file. `satlook.tar.gz` has all files in one download.

## Load it

1. Connect the RS232 cable to the meter and the computer. Turn the meter on, and leave it in the menu.
2. Start the program Emitor Editor of the [manufacturer](https://www.emitor.se/emitor_support_sd1.htm).
3. Make a backup: `Load from Satlook`, then `Save`. Not `Save Text File`: the meter can not read that back.
4. Open the file of your part of the world, and choose `Send to Satlook`. Wait for `Send Complete`.

To go back, open your backup and send it in the same way.

## What is in it

- **Only DVB-S.** The Micro+ and the G2 can not receive DVB-S2.
- At most 4 transponders per satellite. Every satellite gets one before another gets a second.
- **Preferably transponders that are on one satellite only**, so that a lock tells you that the dish points to the right one. Where that
  is not possible, `satellites.txt` names the other satellites after "also". Then look at the name and the orbital position the meter shows.
- The names end with the orbital position: `Astra19E`. A `C` before it is C band: `SES4C22W`.
- Five EasyFind profiles of six satellites, from west to east, with the names of their part of the sky: `13-28E`.
- **A satellite in the list is not always one you can receive.** Many beams cover only a part of the region.
- LNB: universal for Ku band and 5150 MHz for C band. In `americas.smd` Ku band has 10750 MHz, and 11250 MHz for circular
  polarization. Is yours another one? Then change the LNB type in the meter.
- Left out: transponders that only the channel list HansSettings knows. Its licence, CC BY-NC 4.0, does not allow free reuse.

More help: `docs/users/satlook.md` of the main branch; the format: `docs/data/formats/satlook.md`. Licence of these files:
GPL-2.0-or-later, the same terms as satellites.xml (see the README of the branch).
