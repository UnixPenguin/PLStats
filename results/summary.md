# PLStats results

Data: 2016-11-17 to 2026-11-15 (snapshot 2026-11-21), 219,370 results from 92,666 lifters. Percentiles, histograms, the profile map and the formula evaluation count each lifter once (their best result for that metric).

## Cleaning

| Step | Rows left |
|---|---:|
| Full OpenPowerlifting dataset | 4,072,262 |
| US lifters only | 2,135,027 |
| Drug-tested federations | 1,637,683 |
| Raw (unequipped) | 563,768 |
| Full meet (squat + bench + deadlift) | 435,485 |
| Last 10 years | 378,270 |
| Open / Junior / Collegiate divisions | 229,246 |
| Drop DQ, bomb-outs, no-shows, guests | 220,331 |
| Every lift >= 15% of total | 219,412 |
| Bodyweight recorded, sex M/F | 219,370 |

## PCA (one row per lifter: best meet by Dots)

Raw kg (z-scored) variance explained: PC1 94.3%, PC2 3.4%, PC3 2.3%

### Lift log-ratios (clr), M (n = 59,933 lifters)
Variance explained: PC1 61.91%, PC2 38.09%, PC3 0.00%
Mean shares: Squat 35.6%, Bench 23.4%, Deadlift 41.0%

| Loading | PC1 | PC2 |
|---|---:|---:|
| Squat | +0.273 | +0.769 |
| Bench | -0.803 | -0.148 |
| Deadlift | +0.530 | -0.622 |

Variance of log-ratios: squat/deadlift 0.0145, squat/bench 0.0193, deadlift/bench 0.0221
Correlation of bodyweight with shares: Squat +0.212, Bench +0.157, Deadlift -0.323

### Lift log-ratios (clr), F (n = 32,734 lifters)
Variance explained: PC1 58.78%, PC2 41.22%, PC3 0.00%
Mean shares: Squat 36.3%, Bench 20.1%, Deadlift 43.5%

| Loading | PC1 | PC2 |
|---|---:|---:|
| Squat | +0.492 | +0.651 |
| Bench | -0.810 | +0.101 |
| Deadlift | +0.318 | -0.752 |

Variance of log-ratios: squat/deadlift 0.0191, squat/bench 0.0259, deadlift/bench 0.0241
Correlation of bodyweight with shares: Squat +0.157, Bench +0.050, Deadlift -0.190

## Scoring formulas

N-Score fit #5 of 5 (fit 2026-11-23, snapshot 2026-11-21); all fits: docs/data/nscore_history.json.
Method: v2: ln(Total) = ln(a) + b*ln(BW) by least squares, each lifter's results weighted to a total of 1; scale = 500 / 99th percentile of lifters' best Total/(a*BW^b), both sexes pooled

| Sex | a | b | R² (log) | test R² power | test R² poly5 | results | lifters |
|---|---:|---:|---:|---:|---:|---:|---:|
| M | 54.49 | 0.509 | 0.253 | 0.250 | 0.286 | 141,979 | 59,933 |
| F | 60.00 | 0.379 | 0.153 | 0.164 | 0.183 | 77,391 | 32,734 |

N-Score scale factor: 334.03

The men/women mean ratio of about 1 for N-Score follows from fitting each sex separately; it is not independent evidence that N-Score is fair across sexes.

| Formula | r(BW) men | r(BW) women | M/F mean | M/F p99 |
|---|---:|---:|---:|---:|
| Wilks | +0.022 | -0.195 | 1.142 | 1.045 |
| Dots | +0.001 | -0.145 | 1.139 | 1.049 |
| IPF GL | +0.003 | -0.110 | 1.129 | 1.040 |
| N-Score | -0.032 | -0.013 | 0.989 | 0.915 |

## Regression

n = 216,692 results from 90,860 lifters with a recorded age (2,678 results without an age left out); R² (log) = 0.714; R² (kg) = 0.701; RMSE = 83.0 kg; peak age = 29.5 (cross-sectional)

SE: cluster-robust (CR1) by lifter; naive i.i.d. SE shown for comparison.

| Term | Coef | SE (clustered) | SE (i.i.d.) | % change in total |
|---|---:|---:|---:|---:|
| zBW | +0.0859 | 0.0016 | 0.0007 | +9.0% |
| Male | +0.4618 | 0.0021 | 0.0010 | +58.7% |
| zBW x Male | +0.0309 | 0.0019 | 0.0009 | +3.1% |
| zAge | +0.0145 | 0.0011 | 0.0005 | +1.5% |
| zAge^2 | -0.0169 | 0.0004 | 0.0002 | -1.7% |
| zYear | +0.0189 | 0.0006 | 0.0004 | +1.9% |

Unique ΔR²: Bodyweight 0.073, Sex 0.311, Age 0.012, Year 0.003
