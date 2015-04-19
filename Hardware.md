Pin connectionen i RJ45 kablet boer foelge denne: ![Pin connections](http://www.pfarrell.com/misc/rj45_patch.gif) hvilket ogsaa foelger opsaetningen anvendt i den officielle manua.

Hvilket goer, at jaevnfoer [manualen side 19](http://smartwares.dk/file/185/manual.pdf) saa har vi foelgende mapping af ledninger, kombineret med [eversolar-monitor hardware-siden](https://code.google.com/p/eversolar-monitor/wiki/Hardware) giver flg. tabel:

| Ledning          | Signal    | RS845 |
| ---------------- | --------- | ----- |
| Orange / stribet | TX_RS485A | A     |
| Orange / hel     | TX_RS485B | B     |
| Groen  / stribet | RX_RS485A | A     |
| Blaa   / hel     | GND       | GND   |
| Blaa   / stribet | GND       | GND   |
| Groen  / hel     | RX_RS485B | B     |
| Brun   / stribet | +7V       | N/A   |
| Brun   / hel     | +7V       | N/A   |