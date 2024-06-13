## RLC PT2 Specific Information
| General Info | - |
| - | - |
| Engine | CMI QSK95 |
| Power Output | 3,000hp |
| Truck Type | SIE SF4 |
| Axles | 4 |
| Traction Motors | 4 |
| Minimum Weight | 260,000lbs |
| Maximum Weight | 288,000lbs |
| Model Base Speed | 75mph |
| Top Speed | 75mph ⚠ |
***
| Electrical System | - |
| - | - |
| Alternator Max Current | 3,020A (1) (2) ⚠ |
| Max Traction Motor (TM) Current | 755A (1) (2) ⚠ |
| Max Continuous TM Current | 755A (1) (2) ⚠ |
| Traction Motor Type | AC (SIE 1TB2630) |
| Factor Of Adhesion | 40.7% |
| Transition Mode | Automatic, no Selector |
| Transition Groups | 1 |
| Transition Shunts | 1 |
| Alternator Transition | No |
| Traction Control | ETC |
| Dynamic Braking (DB) Mode (if used) | Electric Blowers |
| DB Max Current | 755A ⚠ |
| DB Max Continuous Current | 755A ⚠ |
| Blended Braking | No |
***
| Miscellaneous | - |
| - | - |
| Head End Power (HEP) | No |
| HEP Consumption | N/A |
| HEP Stand By/Run Mode | N/A |
| Load Ramp Speed | 1A/Tick |
| TM Overload Protection | N/A |
| Starter Mode | Fully Automatic Start |
| Air Brake Schedule | 26L |
| Compressor CFM | 153cfm (Atlas Copco GAR 37 Screw Type Compressor) (2) ⚠ |
| Main Reservoir Volume | 35cu-ft ⚠ |
***
### Notes
(1) AC electrical gear is _three-phase_. Value shown here is for a single phase; the value used by RLC PT2 should be **3 times** the value shown. This is done by typing "*3" (without quotes) after the number value when editing the locomotive config in the E2 editor.

(2) Data shown here is taken from [the official RLC PT2 wiki's SD70MAC page](https://github.com/MagnumMacKivler/RLCPT2/wiki/SD70MAC), only because we know it works and that also uses Siemens electrical gear. Once info for the intended traction motors is found, this info will be altered to suit.

(3) The Australian CRRC SDA1s have two compressors, presumably to speed up air recharging times compared to a single one. I'm not sure if the Siemens Chargers have just one screw type compressor or if they have two. If it is the latter, the value should be double what's shown here in PT2.