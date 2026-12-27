# Building a single-phase transformer

A 200 VA, 220 V to 165 V transformer, designed on paper, wound, assembled and then tested in the lab.

## Design

| Item | Value |
| --- | --- |
| Rating | 200 VA at 50 Hz |
| Voltage | 220 V to 165 V |
| Rated current | 0.909 A and 1.212 A |
| Turns | 460 and 345 (about 2.09 turns per volt) |
| Wire | SWG 24 and SWG 21 |
| Bobbin | about 2.24 sq in |
| Peak flux density used | 1.2 T |

The core sheets came from old transformers to save money, which cost a little efficiency. The coils were wound on a winding machine, because winding by hand was slow and easy to get wrong.

## Tests

| Test | Voltage | Current | Power |
| --- | --- | --- | --- |
| Open circuit | 220 V | 0.25 A | 15 W |
| Short circuit | 11.3 V | 0.909 A | 10 W |

These two tests give the equivalent circuit. Its series resistance came out at 12.1 Ω. Measuring the windings with a multimeter gave 11.47 Ω, which is close.

![Equivalent circuit seen from the 220 V side](images/equivalent-circuit.jpg)

## Results at full load

| Load | Voltage regulation | Efficiency |
| --- | --- | --- |
| 0.8 power factor, lagging | 4.73% | 85.8% |
| 1.0 power factor | 5% | 88.3% |
| 0.8 power factor, leading | 3.37% | 83.3% |

These are calculated from the measured equivalent circuit.

[Watch the video](https://youtu.be/2rw3umaXOuo)

## Team

Sheikh Tariful Islam, Md. Nasimul Islam Nayem, Ilias Ahmad, Abdullah Al Mamun, Abdullah Al Zaber and Kamal Al Hasan. Made for EEE 206, Energy Conversion Laboratory, BUET, 2023.
