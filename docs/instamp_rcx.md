
# CACE Summary for instamp

**netlist source**: rcx

|      Parameter       |         Tool         |     Result      | Min Limit  |  Min Value   | Typ Target |  Typ Value   | Max Limit  |  Max Value   |  Status  |
| :------------------- | :------------------- | :-------------- | ---------: | -----------: | ---------: | -----------: | ---------: | -----------: | :------: |
| Gain 26dB            | ngspice              | gain                 |           24 dB |  26.121 dB |        26 dB |  26.237 dB |        28 dB |  26.354 dB |   Pass ✅    |
| Gain 26dB            | ngspice              | bw                   |         100 kHz | 104.380 kHz |      300 kHz | 110.504 kHz |            ​ |          ​ |   Pass ✅    |
| Gain (20dB)          | ngspice              | gain                 |           18 dB |  20.048 dB |        20 dB |  20.161 dB |        22 dB |  20.274 dB |   Pass ✅    |
| Gain (20dB)          | ngspice              | bw                   |         100 kHz | 214.630 kHz |      200 kHz | 227.723 kHz |            ​ |          ​ |   Pass ✅    |
| Rise, fall and slew  | ngspice              | rise                 |          100 ns | 288.743 ns |       300 ns | 308.863 ns |       500 ns | 328.983 ns |   Pass ✅    |
| Rise, fall and slew  | ngspice              | fall                 |          100 ns | 272.450 ns |       300 ns | 285.757 ns |       500 ns | 299.065 ns |   Pass ✅    |
| Rise, fall and slew  | ngspice              | sr_rise              |        0.5 V/us | 0.685 V/us |     0.8 V/us | 0.729 V/us |     1.5 V/us | 0.774 V/us |   Pass ✅    |
| Rise, fall and slew  | ngspice              | sr_fall              |        0.5 V/us | 0.753 V/us |     0.8 V/us | 0.787 V/us |     1.5 V/us | 0.820 V/us |   Pass ✅    |
| Rise, fall and slew  | ngspice              | over                 |               ​ |          ​ |         1 mV |   2.589 mV |         3 mV |   3.820 mV |   Pass ✅    |
| Rise, fall and slew  | ngspice              | under                |               ​ |          ​ |         1 mV |   4.243 mV |         3 mV |   5.073 mV |   Pass ✅    |
| Rise, fall and slew  | ngspice              | ivdd                 |               ​ |          ​ |       500 uA |   0.000 uA |       750 uA |   0.000 uA |   Pass ✅    |
| CMRR and PSRR        | ngspice              | CMRR                 |           60 dB |   1.913 dB |        70 dB |  46.124 dB |            ​ |          ​ |   Pass ✅    |
| CMRR and PSRR        | ngspice              | PSRR                 |           60 dB | -13.533 dB |        70 dB |  34.452 dB |            ​ |          ​ |   Pass ✅    |
| Noise                | ngspice              | noise                |               ​ |          ​ |       100 uV | 3182.820 uV |       300 uV | 3253.530 uV |   Pass ✅    |
| Netgen LVS           | netgen_lvs           | lvs_errors           |               ​ |          ​ |            ​ |          ​ |            0 |          0 |   Pass ✅    |
| Magic DRC            | magic_drc            | drc_errors           |               ​ |          ​ |            ​ |          ​ |            0 |          0 |   Pass ✅    |
| Magic Antenna        | magic_antenna_check  | antenna_violations   |               ​ |          ​ |            ​ |          ​ |            0 |          0 |   Pass ✅    |


## Plots

## gain_vs_temperature

![gain_vs_temperature](./instamp/rcx/gain_vs_temperature.png)

## gain_vs_temperature

![gain_vs_temperature](./instamp/rcx/gain_vs_temperature.png)
