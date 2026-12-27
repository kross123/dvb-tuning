# Reception per country and dish size

Made 2026-12-27 22:24 UTC from main [c08162d3](https://github.com/kevinrossnl/dvb-tuning/commit/c08162d3e11eed556eeca48489ac97d74afa70f2), run [52180319783](https://github.com/kevinrossnl/dvb-tuning/actions/runs/52180319783).

Made from the signal values of receiver scans (docs/how-it-works/signal-values.md, "Signal values"): per transponder of satellites.xml, country and dish band, how many receivers tried it, how many locked it, and the median margin above the SNR its modulation and code rate need. A cell is only published with receivers of at least 3 different accounts; nothing is published per receiver. Scans count for 90 days. The data is in `satellites-reception.json`.

No cell has receivers of 3 accounts yet.
