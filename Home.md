Welcome to the ColorSelector wiki!

## Experiments
Experiments 06/11/2022,
| Experiment        | Description           | Double Blind accuracy  | ECE | FHI2022 |
| ------------- |:-------------:| -----:| -----:| -----:|
| fhi360_small_1_21     | 227x227 Images | 64.16% |  | 53.5% |
| fhi360_large_1_21, balance_3s_en_dEdx_big5     | 454x454 Images EV * .25 + dE_dx | 66.4% | 17% | |
| fhi360_large_1_21, balance_3s_en_dEdx_big5b     | 454x454 Images EV * 1 + dE_dx @23 epochs | 70.6% | 5.9% | |
| fhi360_large_1_21, balance_3s_en_dEdx_big5b     | 454x454 Images EV * 1 + dE_dx @150 epochs | 69.7% | 10.4% | |
| fhi360_large_1_21, balance_3s_en_dEdx_big5c     | Above + Augment, noise 15SD | 72.6% | 12.2% | 76.5% |
| fhi360_large_1_21, balance_3s_en_dEdx_big5d     | Above + Augment, noise 20SD, shift 5, zoom[.98,1.02]  | 74.0% | 7.8% | 75.8% |
| fhi360_large_1_21, balance_3s_en_dEdx_big5e     | Above + Augment, noise 40SD, shift 10, zoom[.96,1.04]   | 73.8% | 10.5% | 76.4% |
| fhi360_large_1_21, balance_3s_en_dEdx_big5f     | Above + Augment, noise 40SD, shift 10, zoom[.96,1.04], bright[.8,1.2]  | 75.0% | 8.4% | |


