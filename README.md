# UMiSSN – zadanie 3: detekcja małych i bardzo małych obiektów

Notebook: `umsin-progect_CLEAN.ipynb`. Wyniki: `results/`, tabele i wykresy do sprawozdania: `report/`.

## Wyniki

| name                 | dataset   | approach   | variant   |    AP |   AP50 |   AP75 |   AP_vt |   AP_t |   AP_s |   Precision |   Recall |    fps |
|:---------------------|:----------|:-----------|:----------|------:|-------:|-------:|--------:|-------:|-------:|------------:|---------:|-------:|
| A_DC_512x512         | DC        | A          | 512x512   | 11.21 |  25.84 |   7.27 |     nan |    nan |    nan |       72.59 |    14.41 |  59.55 |
| A_ZF_160x256         | ZF        | A          | 160x256   | 45.64 |  85.71 |  43.88 |       0 |    nan |      0 |       86.02 |    85.69 | 122.31 |
| B_DC_DC_small        | DC        | B          | DC_small  |  0    |   0    |   0    |     nan |    nan |    nan |        0    |     0    |   5.21 |
| B_ZF_ZeF20           | ZF        | B          | ZeF20     | 46.05 |  79.47 |  42.52 |       0 |    nan |      0 |       50.14 |    90.83 |  13.02 |
| B_DC_DC_tiny         | DC        | B          | DC_tiny   |  0    |   0    |   0    |     nan |    nan |    nan |        0    |     0    |   9.29 |
| B_DC_DC_medium       | DC        | B          | DC_medium |  0    |   0    |   0    |     nan |    nan |    nan |        0    |     0    |   4.55 |
| Bnotrack_DC_DC_small | DC        | B-notrack  | DC_small  |  0    |   0    |   0    |     nan |    nan |    nan |        0    |     0    |   8.96 |
| Bnotrack_ZF_ZeF20    | ZF        | B-notrack  | ZeF20     | 53.36 |  84.35 |  53.26 |       0 |    nan |      0 |       56.13 |    92.49 |  21.38 |
| F_DC_raw             | DC        | filter     | none      |  0    |   0    |   0    |     nan |    nan |    nan |        0    |     0    |   5.35 |
| F_DC_NMS             | DC        | filter     | NMS       |  0    |   0    |   0    |     nan |    nan |    nan |        0    |     0    | nan    |
| F_DC_OBM             | DC        | filter     | OBM       |  0    |   0    |   0    |     nan |    nan |    nan |        0    |     0    | nan    |
| F_DC_OBS             | DC        | filter     | OBS       |  0    |   0    |   0    |     nan |    nan |    nan |        0    |     0    |   5.11 |
| F_ZF_raw             | ZF        | filter     | none      | 43.93 |  75.38 |  41.27 |       0 |    nan |      0 |       44.43 |    90.52 |  19.35 |
| F_ZF_NMS             | ZF        | filter     | NMS       | 44.58 |  76.91 |  41.76 |       0 |    nan |      0 |       47.26 |    89.96 | nan    |
| F_ZF_OBM             | ZF        | filter     | OBM       | 44    |  76.93 |  41.17 |       0 |    nan |      0 |       47.27 |    89.98 | nan    |
| F_ZF_OBS             | ZF        | filter     | OBS       | 46.05 |  79.47 |  42.52 |       0 |    nan |      0 |       50.14 |    90.83 |  19.31 |
