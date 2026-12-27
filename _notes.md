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

```
Results of 32HL vs 16HL (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 141.73 +/- 36.18, nElo: 186.81 +/- 42.56
LOS: 100.00 %, DrawRatio: 37.50 %, PairsRatio: 7.89
Games: 256, Wins: 157, Losses: 58, Draws: 41, Points: 177.5 (69.34 %)
Ptnml(0-2): [3, 6, 48, 31, 40], WL/DD Ratio: 23.00
LLR: 2.96 (100.4%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261209_WDL_1_0.agile`

- Hash: `69f160ee3962ea588b0140d97896ac98ec60599205457d781967c6053d4cac1c`
- Arch: `(768->32)x2->1`

### Training

- Data: `20261209.vf`
- WDL: 1.0
- SB: 200

### Notes

```
Results of 20261209 1.0 WDL vs 20261206 32 HL (20000 nodes, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 13.46 +/- 10.05, nElo: 15.94 +/- 11.89
LOS: 99.57 %, DrawRatio: 42.13 %, PairsRatio: 1.19
Games: 3280, Wins: 1401, Losses: 1274, Draws: 605, Points: 1703.5 (51.94 %)
Ptnml(0-2): [210, 224, 691, 259, 256], WL/DD Ratio: 10.33
LLR: 2.96 (100.6%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261209_WDL_0_25.agile`

- Hash: `e4ec83547f7cc01690cca8403578d215bb7dd0f7e0b66adf80628ba61b09c4cf`
- Arch: `(768->32)x2->1`

### Training

- Data: `20261209.vf`
- WDL: 0.25
- SB: 200

### Notes

```
Results of 0.25 WDL vs 1.0 WDL (20000 nodes, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 28.93 +/- 16.76, nElo: 32.78 +/- 18.89
LOS: 99.97 %, DrawRatio: 39.54 %, PairsRatio: 1.35
Games: 1300, Wins: 590, Losses: 482, Draws: 228, Points: 704.0 (54.15 %)
Ptnml(0-2): [81, 86, 257, 96, 130], WL/DD Ratio: 10.17
LLR: 2.97 (100.8%) (-2.94, 2.94) [0.00, 10.00]
```

```
Results of 0.25 WDL vs 1.0 WDL (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 40.00 +/- 18.94, nElo: 51.53 +/- 24.17
LOS: 100.00 %, DrawRatio: 40.30 %, PairsRatio: 1.72
Games: 794, Wins: 347, Losses: 256, Draws: 191, Points: 442.5 (55.73 %)
Ptnml(0-2): [29, 58, 160, 93, 57], WL/DD Ratio: 7.00
LLR: 2.98 (101.2%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261213_32HL.agile`

- Hash: `1105d069f144d2c09564b21bbefb34b2613305030e33c64e0f69489448f8c1b5`
- Arch: `(768->32)x2->1`

### Training

- Data: `20261212.vf`
- WDL: 0.25
- SB: 200

### Notes

```
Results of 20261213_32HL vs 20261209_WDL_0_25 (20000 nodes, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 8.75 +/- 7.01, nElo: 10.22 +/- 8.19
LOS: 99.28 %, DrawRatio: 38.24 %, PairsRatio: 1.11
Games: 6914, Wins: 2784, Losses: 2610, Draws: 1520, Points: 3544.0 (51.26 %)
Ptnml(0-2): [457, 556, 1322, 600, 522], WL/DD Ratio: 6.26
LLR: 2.99 (101.4%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261213_64HL.agile`

- Hash: `ef4a944b219576d843324e7661a057de9a76de8e574dc04b4440b7b9d772d0b3`
- Arch: `(768->64)x2->1`

### Training

- Data: `20261213.vf`
- WDL: 0.25
- SB: 200

### Notes

```
Results of 64HL vs 32HL (20000 nodes, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 128.80 +/- 37.16, nElo: 154.61 +/- 40.55
LOS: 100.00 %, DrawRatio: 31.21 %, PairsRatio: 4.11
Games: 282, Wins: 162, Losses: 62, Draws: 58, Points: 191.0 (67.73 %)
Ptnml(0-2): [5, 14, 44, 32, 46], WL/DD Ratio: 6.33
LLR: 2.95 (100.3%) (-2.94, 2.94) [0.00, 10.00]
```

```
Results of 64HL vs 32HL (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 116.36 +/- 34.04, nElo: 148.25 +/- 40.13
LOS: 100.00 %, DrawRatio: 37.50 %, PairsRatio: 4.00
Games: 288, Wins: 152, Losses: 59, Draws: 77, Points: 190.5 (66.15 %)
Ptnml(0-2): [3, 15, 54, 30, 42], WL/DD Ratio: 2.38
LLR: 2.97 (100.7%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261219_64HL.agile`

- Hash: `08122b1698925a820a610e865fc593fdf1f62d994a301ade8b7b96127c21e3ff`
- Arch: `(768->64)x2->1`

### Training

- Data: `20261219.vf`
- WDL: 0.25
- SB: 200

### Notes

```
Results of 20261219_64HL vs 20261213_64HL (20000 nodes, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 18.80 +/- 12.74, nElo: 22.04 +/- 14.90
LOS: 99.81 %, DrawRatio: 38.47 %, PairsRatio: 1.18
Games: 2090, Wins: 883, Losses: 770, Draws: 437, Points: 1101.5 (52.70 %)
Ptnml(0-2): [118, 177, 402, 170, 178], WL/DD Ratio: 7.93
LLR: 2.94 (100.0%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261219_128HL.agile`

- Hash: `2219a47e161d55016675bf65ccb5c520386d4c9041c808d88698ec8e50014837`
- Arch: `(768->128)x2->1`

### Training

- Data: `20261219.vf`
- WDL: 0.25
- SB: 200

### Notes

Upgrade to 256 HL.

```
Results of 128 HL vs 64 HL (20000 nodes, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 112.92 +/- 34.95, nElo: 130.77 +/- 37.60
LOS: 100.00 %, DrawRatio: 29.27 %, PairsRatio: 3.46
Games: 328, Wins: 179, Losses: 76, Draws: 73, Points: 215.5 (65.70 %)
Ptnml(0-2): [10, 16, 48, 41, 49], WL/DD Ratio: 5.00
LLR: 2.97 (101.0%) (-2.94, 2.94) [0.00, 10.00]
```

```
Results of 128 HL vs 64 HL (10+0.1, NULL, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 95.90 +/- 30.50, nElo: 122.84 +/- 37.04
LOS: 100.00 %, DrawRatio: 33.14 %, PairsRatio: 3.04
Games: 338, Wins: 165, Losses: 74, Draws: 99, Points: 214.5 (63.46 %)
Ptnml(0-2): [5, 23, 56, 46, 39], WL/DD Ratio: 2.73
LLR: 2.97 (100.9%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261226_128HL.agile`

- Hash: `9c6e108af42a1088210077a1088352b667921942723916dc20f91053b5e14f27`
- Arch: `(768->128)x2->1`

### Training

- Data: `20261226.vf`
- WDL: 0.25
- SB: 200

### Notes

```
Results of 20261226_128HL vs 20261219_128HL (20000 nodes, 1t, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 18.60 +/- 12.53, nElo: 22.15 +/- 14.88
LOS: 99.82 %, DrawRatio: 35.72 %, PairsRatio: 1.24
Games: 2094, Wins: 833, Losses: 721, Draws: 540, Points: 1103.0 (52.67 %)
Ptnml(0-2): [116, 184, 374, 218, 155], WL/DD Ratio: 4.42
LLR: 2.96 (100.5%) (-2.94, 2.94) [0.00, 10.00]
```

## `20261226_256.agile`

Hash: `1766a8970c5a453cf2c7b1b14587dbe3c0e9ebb130d3d6906fcd8f88c1d841e1`
Arch: `(768->256)x2->1`

### Training

- Data: `20261226.vf`
- WDL: 0.25
- SB: 200

### Notes

```
Results of 256 HL vs 128 HL (20000 nodes, 1t, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 80.77 +/- 28.96, nElo: 96.78 +/- 33.39
LOS: 100.00 %, DrawRatio: 34.13 %, PairsRatio: 2.42
Games: 416, Wins: 206, Losses: 111, Draws: 99, Points: 255.5 (61.42 %)
Ptnml(0-2): [12, 28, 71, 47, 50], WL/DD Ratio: 4.92
LLR: 2.95 (100.3%) (-2.94, 2.94) [0.00, 10.00]
```

```
Results of 256 HL vs 128 HL (10+0.1, 1t, 16MB, UHO_Lichess_4852_v1.epd):
Elo: 76.43 +/- 26.20, nElo: 104.34 +/- 34.57
LOS: 100.00 %, DrawRatio: 34.54 %, PairsRatio: 2.53
Games: 388, Wins: 165, Losses: 81, Draws: 142, Points: 236.0 (60.82 %)
Ptnml(0-2): [4, 32, 67, 58, 33], WL/DD Ratio: 1.58
LLR: 3.00 (101.8%) (-2.94, 2.94) [0.00, 10.00]
```