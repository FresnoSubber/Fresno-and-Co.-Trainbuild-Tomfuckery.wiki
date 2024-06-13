_The ultimate GMTB shitpost diesel locomotive, brought to you by FresnoSubber and WestAusMan98._

Are you a passenger rail operator who owns the Siemens ACS-64 and/or any one of the many variants of Charger diesel locomotives? Do you want to get into the heavy freight sector but are anal about parts commonality? The FC-44C (**F**reight **C**harger-**4**,**4**00hp **C**o-Co) is for you!

## RLC PT2 Specific Information
| General Info | - |
| - | - |
| Engine | CMI QSK95 |
| Power Output | 4,400hp |
| Truck Type | SIE SF6 |
| Axles | 6 |
| Traction Motors | 6 |
| Minimum Weight | 408,000lbs ⚠ |
| Maximum Weight | 432,000lbs |
| Model Base Speed | 75mph |
| Top Speed | 75mph |
***
| Electrical System | - |
| - | - |
| Alternator Max Current | 4,530A (1) (2) ⚠ |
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