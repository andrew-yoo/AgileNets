# Notes

## `20261119_random0.agile`

- Hash: `54206544622d0f26be7b23a1ac3dcd527809d94e669c13bf711830323cadce98`
- Arch: `(768->16)x2->1`
- Data: None

### Notes

- Random net

## `20261120_random1.agile`

- Hash: `5c26c2d8b1a6213333521d100ddc133281f6c6807bccea7643244d835813e0fd`
- Arch: `(768->16)x2->1`

### Training

- Data: `20261120_random0.vf`
- WDL: 1.0
- SB: 100

### Notes

```
Results of random1 vs random0 (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: inf +/- -nan, nElo: inf +/- -nan
LOS: 100.00 %, DrawRatio: 0.00 %, PairsRatio: inf
Games: 148, Wins: 148, Losses: 0, Draws: 0, Points: 148.0 (100.00 %)
Ptnml(0-2): [0, 0, 0, 0, 74], WL/DD Ratio: -nan
LLR: 2.95 (100.2%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261121_random2.agile`

- Hash: `e9f1ff1406f20a29383329e099d6872c028545467b1538e05ecbdd6c451ae46c`
- Arch: `(768->16)x2->1`

### Training
- Data: `20261121_random1.vf`
- WDL: 1.0
- SB: 100

### Notes

```
Results of random2 vs random1 (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 869.27 +/- nan, nElo: 2113.37 +/- 55.60
LOS: 100.00 %, DrawRatio: 1.33 %, PairsRatio: inf
Games: 150, Wins: 149, Losses: 1, Draws: 0, Points: 149.0 (99.33 %)
Ptnml(0-2): [0, 0, 1, 0, 74], WL/DD Ratio: inf
LLR: 2.97 (100.9%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261122_random3.agile`

- Hash: `e9f1ff1406f20a29383329e099d6872c028545467b1538e05ecbdd6c451ae46c`
- Arch: `(768->16)x2->1`

### Training
- Data: `20261122_random2.vf`
- WDL: 1.0
- SB: 100

### Notes

```
Results of random3 vs random2 (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 381.70 +/- 92.42, nElo: 466.31 +/- 52.23
LOS: 100.00 %, DrawRatio: 16.47 %, PairsRatio: 70.00
Games: 170, Wins: 152, Losses: 16, Draws: 2, Points: 153.0 (90.00 %)
Ptnml(0-2): [1, 0, 14, 2, 68], WL/DD Ratio: inf
LLR: 2.98 (101.3%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261123_random4.agile`

- Hash: `7c6abbf59088d06b24fd1bd41e95de45af00ea59ed8db235ddfa2e8e604616fa`
- Arch: `(768->16)x2->1`

### Training

- Data: `20261123_random3.vf`
- WDL: 1.0
- SB: 100

### Notes

```
Results of random4 vs random3 (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 92.42 +/- 32.27, nElo: 102.03 +/- 33.88
LOS: 100.00 %, DrawRatio: 33.66 %, PairsRatio: 2.62
Games: 404, Wins: 223, Losses: 118, Draws: 63, Points: 254.5 (63.00 %)
Ptnml(0-2): [17, 20, 68, 35, 62], WL/DD Ratio: 16.00
LLR: 2.99 (101.7%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261124_random5.agile`

- Hash: `405c0095fdb4ae46463ae6f4a2d8424088971d074cdec6253f1e43c2f60e3382`
- Arch: `(768->16)x2->1`

### Training

- Data: `20261124_random4.vf`
- WDL: 1.0
- SB: 100

### Notes

- Probably a bit better than random4, but the iterations seem to have plateaued.

```
Results of random5 vs random4 (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 11.45 +/- 19.05, nElo: 12.95 +/- 21.51
LOS: 88.09 %, DrawRatio: 41.52 %, PairsRatio: 1.17
Games: 1002, Wins: 441, Losses: 408, Draws: 153, Points: 517.5 (51.65 %)
Ptnml(0-2): [77, 58, 208, 71, 87], WL/DD Ratio: 16.33
LLR: 0.66 (22.3%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261130.agile`

- Hash: `e4f52087ffc134e0f8e2b521cb37d521b9a56686b3bc79230278f453ca853ea2`
- Arch: `(768->16)x2->1`

### Training

- Data: `20261129.vf`
- WDL: 1.0
- SB: 200

### Notes

```
Results of 20261130 vs 20261124_random5 (20000 nodes, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 130.89 +/- 41.18, nElo: 134.92 +/- 38.43
LOS: 100.00 %, DrawRatio: 27.39 %, PairsRatio: 3.38
Games: 314, Wins: 196, Losses: 83, Draws: 35, Points: 213.5 (67.99 %)
Ptnml(0-2): [14, 12, 43, 23, 65], WL/DD Ratio: inf
LLR: 2.95 (100.3%) (-2.94, 2.94) [0.00, 10.00]
```

```
Results of New vs Old (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 149.31 +/- 41.83, nElo: 166.81 +/- 41.14
LOS: 100.00 %, DrawRatio: 27.74 %, PairsRatio: 5.19
Games: 274, Wins: 168, Losses: 57, Draws: 49, Points: 192.5 (70.26 %)
Ptnml(0-2): [9, 7, 38, 30, 53], WL/DD Ratio: 5.33
LLR: 2.96 (100.6%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261206_16HL.agile`

- Hash: `718dc0551a1ae6dae8a6ac492e342cb8752a267ad1065fb764fdaaf2563cc405`
- Arch: `(768->16)x2->1`

### Training

- Data: `20261202.vf`, `20261206.vf`
- WDL: 1.0
- SB: 200

### Notes

Failed SPRT, but using it as a reference to compare 16 vs 32 HL nets trained on the same data.

```
Results of 20261206_16HL vs 20261130 (20000 nodes, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: -0.15 +/- 7.41, nElo: -0.16 +/- 8.13
LOS: 48.43 %, DrawRatio: 37.38 %, PairsRatio: 0.98
Games: 7020, Wins: 2958, Losses: 2961, Draws: 1101, Points: 3508.5 (49.98 %)
Ptnml(0-2): [598, 510, 1312, 477, 613], WL/DD Ratio: 22.02
LLR: -3.00 (-102.0%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261206_32HL.agile`

- Hash: `c7819203b5209954a7a2a216e91818e047ec325c6f5a292f0b9a7c3bbe497390`
- Arch: `(768->32)x2->1`

### Training

- Data: `20261202.vf`, `20261206.vf`
- WDL: 1.0
- SB: 200

### Notes

Moving to 32 HL.

```
Results of 32HL vs 16HL (20000 nodes, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 138.82 +/- 39.75, nElo: 160.47 +/- 41.14
LOS: 100.00 %, DrawRatio: 34.31 %, PairsRatio: 4.62
Games: 274, Wins: 170, Losses: 66, Draws: 38, Points: 189.0 (68.98 %)
Ptnml(0-2): [6, 10, 47, 22, 52], WL/DD Ratio: 14.67
LLR: 2.95 (100.2%) (-2.94, 2.94) [0.00, 10.00]
```