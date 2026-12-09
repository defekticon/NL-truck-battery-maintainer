# Truck battery maintainer from camper solar

Keeps a 2011 Ford F350 6.7 diesel's two starting batteries topped up from a Northern Lite 9-6 truck camper's 900 Ah lithium bank and 600 W of solar.

A Victron Orion-Tr Smart 12/12-18 isolated DC-DC charger is wired **in reverse** (camper lithium → truck batteries) through the Marinco 3-pin cord set's pin 2. A normally-closed relay driven by the truck's ignition signal (pin 3) shuts it off whenever the engine runs, so it never fights the factory Dometic DCC1212-40 DC-DC charger.

**Open the full page:** [`index.html`](index.html) (schematic, photo callouts, Northern Lite system context, VictronConnect settings, parts list, install and test steps). If GitHub Pages is enabled, it is served at `https://defekticon.github.io/NL-truck-battery-maintainer/`.

## How it works

| Situation | Pin 3 | Relay K1 | Orion (new) | Factory DCC1212-40 |
|---|---|---|---|---|
| Parked, camper on truck | 0V | Relaxed, 87a closed | On: lithium → truck | Off |
| Engine running | 12V | Energized, 87a open | Off | On: truck → lithium |
| Camper off the truck | Open | Relaxed | Off (SW1 off) | Off |

## Parts list

| Ref | Part | Brand / part no. | Qty |
|---|---|---|---|
| — | Orion-Tr Smart 12/12-18A (220W) isolated DC-DC charger | Victron **ORI121222120** | 1 |
| F1, F2, F3 | In-line ATO/ATC fuse holder, 12 AWG pigtails, 30A max | Blue Sea **5064** (5065 waterproof) | 3 |
| F1, F2 | 30A ATC blade fuse, 32V | Bussmann **ATC-30** | 2 + spares |
| F3 | 3A ATC blade fuse, 32V | Bussmann **ATC-3** | 1 + spare |
| SW1 | WeatherDeck toggle switch, SPST ON-OFF, 15A | Blue Sea **4150** (boot: 4138, optional) | 1 |
| Node A | PowerPost, 5/16"-18 stud | Blue Sea **2002** | 1 |
| K1 | ISO mini relay, Form C (SPDT), 12V, NO 40A / NC 30A, diode, bracket | Littelfuse **RC-400112-DN** | 1 |
| — | 6 AWG ring lugs, 5/16" | tinned copper | 2 |
| — | 12 AWG ring lugs (5/16" for node A; sized to bus studs) | tinned copper | 4–5 |
| — | 0.25" insulated female quick-disconnects, 18–22 AWG | — | 6 |
| — | Step-down butt splice 12→18 AWG, heat-shrink | — | 2 |
| Node B | 2-into-1 heat-shrink butt splice (pin 3 tap) | — | 1 |
| — | 12 AWG tinned wire: red ~10 ft, black ~5 ft | — | — |
| — | 18 AWG tinned wire, two colours, ~15 ft | — | — |

## Wiring summary

- **F1 (30A):** lithium + bus → Orion input +
- **F2 (30A):** Orion output + → node A (tap on the pin 2 positive line, upstream of the factory charger)
- **Negatives:** Orion input − **and** output − → camper − bus (the Orion is isolated)
- **K1 relay:** 86 → node B (pin 3 ignition), 85 → ground, 30 → SW1 → F3 (3A) → lithium + bus, 87a → Orion **H** pin. Remove the factory L–H bridge.

## VictronConnect settings

| Setting | Value |
|---|---|
| Function | Charger |
| Battery preset | AGM (or user-defined from the battery label; ~14.4V absorption, 13.5–13.8V float) |
| Engine shutdown detection | Off |
| Input voltage lock-out | 12.9V lock-out / 13.5V restart (or 13.2V / 13.7V for mostly solar-only) |

## Tests

1. **Parked:** truck off, SW1 on. The Orion charges; truck battery voltage climbs toward 13.6–14.4V. **The factory charger's blue LED must stay off.**
2. **Running:** start the truck. K1 clicks, the Orion stops, the factory charger runs.
3. **Unplugged:** SW1 off, unplug. Camper pin 2 reads 0V.

Turn SW1 off before removing the camper and for long storage without sun.

## Sources

- [Northern Lite DC-DC charger cord set dealer instructions](https://northern-lite.com/wp-content/uploads/2026/06/Dealer-Installation-Instructions-DCDC-Charger-Cord-Set-2.pdf)
- [Northern Lite 600–900 Ah option block diagram, S-S-ELEC-0002-04 Rev 04](https://northern-lite.com/wp-content/uploads/2026/09/S-S-ELEC-0002-04.pdf)
- [Dometic PerfectCharge DCC manual](https://media.dometic.com/externalassets/08-0802-080208-080208003_9600003755_100277.pdf)
- [Victron Orion-Tr Smart isolated manual](https://www.victronenergy.com/media/pg/Orion-Tr_Smart_DC-DC_Charger_-_Isolated/en/installation.html)

Photo callouts and the system diagram are read from a photo and Northern Lite's drawing, not traced. Verify every connection with a meter before cutting anything.
