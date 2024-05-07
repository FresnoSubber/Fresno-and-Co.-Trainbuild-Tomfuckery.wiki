![tuff](https://www.railpictures.net/images/d1/9/7/6/6976.1351250212.jpg)

_SD70ACe demonstrator EMDX 1201 stands still with NS 055 at Huntingburg, IN on October 25th, 2012. This locomotive was unique in the batch of demonstrators it was a part of in that it had Caterpillar yellow in place of the standard blue, representing the fact that EMD had been purchased by Progress Rail, who themselves were owned by Caterpillar. It would become Arkansas & Missouri 70 in 2013. Photo credit Casey Thomason (railpictures.net)_

## RLC PT2 Specific Information
| General Info | - |
| - | - |
| Engine | EMD 16-710G3C-T2 (1) |
| Power Output | 4,300hp |
| Truck Type | EMD HTSC-2 (2) |
| Axles | 6 |
| Traction Motors | 6 |
| Minimum Weight | 420,000lbs ⚠ |
| Maximum Weight | 432,000lbs |
| Model Base Speed | 70mph |
| Top Speed | 70mph |
***
| Electrical System | - |
| - | - |
| Alternator Max Current | 11,460A (3) |
| Max Traction Motor (TM) Current | 1,910A (3) |
| Max Continuous TM Current | 1,910A (3) |
| Traction Motor Type | AC (EMD A3432) |
| Factor Of Adhesion | 46.3% ⚠ |
| Transition Mode | Automatic, no Selector |
| Transition Groups | 1 |
| Transition Shunts | 1 |
| Alternator Transition | No |
| Traction Control | ETC |
| Dynamic Braking (DB) Mode (if used) | Electric Blowers (4) |
| DB Max Current | 1,910A ⚠ |
| DB Max Continuous Current | 1,910A ⚠ |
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
| Compressor CFM | 268 ([Gardner Denver WLASC](https://github.com/MagnumMacKivler/RLCPT2/wiki/Compressor-Options) @ 950rpm) |
| Main Reservoir Volume | 35cu-ft ⚠ |
***
### Notes
(1) Units built from 2012-onwards use the 16-710G3C-T3 engine.

(2) For those who want a steerable type truck, the HTCR-4 is optional. Side note: NS 1000 has been riding on HTCR-6 trucks for a while (these are typically found underneath the SD70ACe-T4) but it's unclear if it ever became a factory option for the standard SD70ACe.

(3) AC electrical gear is _three-phase_. Value shown here is for a single phase; the value used by RLC PT2 should be **3 times** the value shown. This is done by typing "*3" (without quotes) after the number value when editing the locomotive config in the E2 editor.

(4) Whenever dynamic braking application is made, the engine revs to 370rpm (N2), 490rpm (N3) if under heavy dynamic braking.