# Services

The services (channels) the sources report, per group: `services.json` (the data; format and fields in docs/data/services.md and schemas/services.schema.json of the main branch), `lamedb5` (the same for enigma2) and `channels.dvbv5` (the same for Linux DVB programs) and `channels.conf` (the same for VDR). In `services.json` the delivery system is written in the singular (`"delivery": "cable"`).

- [satellites/](satellites/): satellite, one folder per orbital position
- [cables/](cables/): cable, one folder per network key of the cable provider in cables.xml
- [terrestrial/](terrestrial/): terrestrial, one folder per network key of the terrestrial region in terrestrial.xml
