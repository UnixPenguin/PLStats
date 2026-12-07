# PLStats results

Data: 2016-12-02 to 2026-11-29 (snapshot 2026-12-05), 221,152 results from 93,291 lifters. Percentiles, histograms, the profile map and the formula evaluation count each lifter once (their best result for that metric).

## Cleaning

| Step | Rows left |
|---|---:|
| Full OpenPowerlifting dataset | 4,086,070 |
| US lifters only | 2,139,654 |
| Drug-tested federations | 1,641,662 |
| Raw (unequipped) | 567,534 |
| Full meet (squat + bench + deadlift) | 438,839 |
| Last 10 years | 381,082 |
| Open / Junior / Collegiate divisions | 231,118 |
| Drop DQ, bomb-outs, no-shows, guests | 222,121 |
| Every lift >= 15% of total | 221,194 |
| Bodyweight recorded, sex M/F | 221,152 |

## PCA (one row per lifter: best meet by Dots)

Raw kg (z-scored) variance explained: PC1 94.3%, PC2 3.4%, PC3 2.3%

### Lift log-ratios (clr), M (n = 60,368 lifters)
Variance explained: PC1 61.89%, PC2 38.11%, PC3 0.00%
Mean shares: Squat 35.6%, Bench 23.4%, Deadlift 41.0%

| Loading | PC1 | PC2 |
|---|---:|---:|
| Squat | +0.275 | +0.769 |
| Bench | -0.803 | -0.146 |
| Deadlift | +0.528 | -0.623 |

Variance of log-ratios: squat/deadlift 0.0145, squat/bench 0.0194, deadlift/bench 0.0221
Correlation of bodyweight with shares: Squat +0.212, Bench +0.156, Deadlift -0.322

### Lift log-ratios (clr), F (n = 32,924 lifters)
Variance explained: PC1 58.80%, PC2 41.20%, PC3 0.00%
Mean shares: Squat 36.3%, Bench 20.2%, Deadlift 43.5%

| Loading | PC1 | PC2 |
|---|---:|---:|
| Squat | +0.493 | +0.651 |
| Bench | -0.810 | +0.102 |
| Deadlift | +0.317 | -0.752 |

Variance of log-ratios: squat/deadlift 0.0192, squat/bench 0.0260, deadlift/bench 0.0242
Correlation of bodyweight with shares: Squat +0.156, Bench +0.049, Deadlift -0.189

## Scoring formulas

N-Score fit #7 of 7 (fit 2026-12-07, snapshot 2026-12-05); all fits: docs/data/nscore_history.json.
Method: v2: ln(Total) = ln(a) + b*ln(BW) by least squares, each lifter's results weighted to a total of 1; scale = 500 / 99th percentile of lifters' best Total/(a*BW^b), both sexes pooled

| Sex | a | b | R² (log) | test R² power | test R² poly5 | results | lifters |
|---|---:|---:|---:|---:|---:|---:|---:|
| M | 54.56 | 0.509 | 0.253 | 0.257 | 0.289 | 143,178 | 60,368 |
| F | 59.88 | 0.380 | 0.152 | 0.158 | 0.182 | 77,974 | 32,924 |

N-Score scale factor: 333.89

The men/women mean ratio of about 1 for N-Score follows from fitting each sex separately; it is not independent evidence that N-Score is fair across sexes.

| Formula | r(BW) men | r(BW) women | M/F mean | M/F p99 |
|---|---:|---:|---:|---:|
| Wilks | +0.022 | -0.195 | 1.142 | 1.045 |
| Dots | +0.000 | -0.145 | 1.139 | 1.049 |
| IPF GL | +0.003 | -0.109 | 1.129 | 1.039 |
| N-Score | -0.032 | -0.013 | 0.989 | 0.915 |

## Regression

n = 218,505 results from 91,509 lifters with a recorded age (2,647 results without an age left out); R² (log) = 0.713; R² (kg) = 0.701; RMSE = 83.1 kg; peak age = 29.5 (cross-sectional)

SE: cluster-robust (CR1) by lifter; naive i.i.d. SE shown for comparison.

| Term | Coef | SE (clustered) | SE (i.i.d.) | % change in total |
|---|---:|---:|---:|---:|
| zBW | +0.0862 | 0.0016 | 0.0007 | +9.0% |
| Male | +0.4616 | 0.0021 | 0.0010 | +58.7% |
| zBW x Male | +0.0306 | 0.0019 | 0.0009 | +3.1% |
| zAge | +0.0147 | 0.0010 | 0.0005 | +1.5% |
| zAge^2 | -0.0169 | 0.0004 | 0.0002 | -1.7% |
| zYear | +0.0188 | 0.0006 | 0.0004 | +1.9% |

Unique ΔR²: Bodyweight 0.073, Sex 0.311, Age 0.012, Year 0.003
