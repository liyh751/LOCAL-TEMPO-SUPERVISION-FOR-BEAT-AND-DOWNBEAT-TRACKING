# Local-Tempo Supervision for Beat and Downbeat Tracking

This repository accompanies our ICASSP 2027 submission.

## Contents

1. [Results on GTZAN](#1-results-on-gtzan): every configuration, mean ± SD over three seeds, with the best values in bold and the significant gains marked.
2. [Seed-level comparisons](#2-seed-level-comparisons): every pairwise comparison between configurations, with its seed-level test.
3. [Gains by tempo variation within a track](#3-gains-by-tempo-variation-within-a-track): GTZAN split into steady tracks and tracks whose tempo varies.
4. [Eight-fold cross-validation (corrected Table 2)](#4-eight-fold-cross-validation-corrected-table-2): the corrected Table 2 of the paper, with fold-level tests on ASAP.
5. [Tracks outside 30–240 BPM](#5-tracks-outside-30240-bpm): the training tracks excluded by the tempo filter, and the GTZAN tracks outside the same range.
6. [GTZAN annotation notes](#6-gtzan-annotation-notes): a duplicated recording and beats missing at the start or end, found by listening and confirmed in the data.

The training code and the tempo targets will be released with the final version of the paper.

## 1. Results on GTZAN

- **Test data:** GTZAN, 993 tracks, never used for training or model selection.
- **Models:** BD uses the three published *Beat This!* checkpoints. Every other row was trained by us with seeds 0, 1 and 2, and each seed's checkpoint is selected on the validation set.
- **Inference and metrics:** the native *Beat This!* pipeline (1500-frame chunks, border 6, peak picking); `mir_eval` with the first 5 s trimmed and a ±70 ms window.
- **Values:** mean ± sample SD over the three seeds (%). **Bold**: the best mean in each column.
- **Significance:** each mark means every seed of the row scores above every seed of the comparison model, which gives p = 0.05 in the exact one-sided Mann–Whitney test over seeds (the smallest value attainable with three seeds).
  - † against BD<sub>TF</sub>;
  - ‡ against the excerpt-level model with the same loss weighting (BDT<sub>L</sub> against BDT<sub>G</sub>; BDT<sub>L+UW</sub> against BDT<sub>G+UW</sub>).

| System | Beat F1 | Beat CMLt | Beat AMLt | Downbeat F1 | Downbeat CMLt | Downbeat AMLt |
|---|---|---|---|---|---|---|
| BD (*Beat This!*, published weights) | 89.1 ± 0.4 | 79.8 ± 0.7 | 89.8 ± 0.5 | 78.3 ± 0.5 | 67.2 ± 1.0 | 79.1 ± 0.7 |
| BD<sub>TF</sub> | 89.1 ± 0.3 | 81.3 ± 0.8 | 90.5 ± 0.3 | 77.9 ± 0.8 | 67.5 ± 1.0 | 80.1 ± 0.2 |
| BD<sub>TF+UW</sub> | 89.2 ± 0.4 | 81.0 ± 0.7 | 90.3 ± 0.1 | 78.1 ± 0.4 | 67.6 ± 0.1 | 79.9 ± 0.9 |
| BDT<sub>G</sub> | 89.3 ± 0.1 | 81.0 ± 0.3 | 90.3 ± 0.4 | 77.9 ± 0.2 | 67.1 ± 0.3 | 79.4 ± 0.1 |
| BDT<sub>G+UW</sub> (new) | 89.4 ± 0.1 | 81.3 ± 0.6 | 90.7 ± 0.2 | 78.0 ± 0.2 | **68.1 ± 0.7** | 80.3 ± 0.3 |
| BDT<sub>L</sub> | 89.6 ± 0.2 †‡ | 81.5 ± 0.5 | **91.0 ± 0.3** †‡ | 78.3 ± 0.6 | 66.7 ± 1.1 | 79.5 ± 0.8 |
| BDT<sub>L+UW</sub> | **89.7 ± 0.1** †‡ | **81.6 ± 0.1** | **91.0 ± 0.2** † | **78.6 ± 0.4** ‡ | **68.1 ± 0.5** | **81.4 ± 0.7** †‡ |

- BD<sub>TF</sub>: *Beat This!* retrained on the tempo-filtered training data, on which all rows below it are trained.
- T: a tempo head with an excerpt-level (G) or frame-level (L) target. UW: uncertainty weighting of the losses.
- BDT<sub>G+UW</sub>: the BDT<sub>G</sub> configuration with UW switched on and nothing else changed (trained after submission).
- Per-seed values and selected epochs: [`results/gtzan_per_seed.csv`](results/gtzan_per_seed.csv).

## 2. Seed-level comparisons

- **Cell:** difference of the means (points), and in parentheses how many of the 3 × 3 seed pairs favour the first configuration.
- **Marks:** ✓ = 9/9 (every seed of the first configuration above every seed of the second); ✗ = 0/9. Either gives p = 0.05 in the exact one-sided Mann–Whitney test, the smallest value attainable with three seeds.
- The p-values are not corrected for the number of comparisons.

### 2.1 Against the baseline (each row trained on the same tempo-filtered data)

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BD<sub>TF</sub> | +0.53 (9/9) ✓ | +0.25 (6/9) | +0.50 (9/9) ✓ | +0.76 (7/9) | +0.63 (6/9) | +1.29 (9/9) ✓ |
| BDT<sub>L</sub> − BD<sub>TF</sub> | +0.48 (9/9) ✓ | +0.22 (6/9) | +0.51 (9/9) ✓ | +0.44 (6/9) | −0.78 (2/9) | −0.60 (1/9) |
| BDT<sub>G+UW</sub> (new) − BD<sub>TF</sub> | +0.29 (8/9) | −0.02 (4/9) | +0.22 (7/9) | +0.10 (5/9) | +0.61 (6/9) | +0.19 (7/9) |
| BDT<sub>G</sub> − BD<sub>TF</sub> | +0.16 (6/9) | −0.30 (3/9) | −0.19 (3/9) | +0.03 (4/9) | −0.39 (3/9) | −0.71 (0/9) ✗ |
| BD<sub>TF+UW</sub> − BD<sub>TF</sub> | +0.02 (5/9) | −0.30 (4/9) | −0.22 (2/9) | +0.21 (4/9) | +0.10 (4/9) | −0.17 (3/9) |

### 2.2 Target granularity (frame-level vs. excerpt-level tempo)

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L</sub> − BDT<sub>G</sub> | +0.32 (9/9) ✓ | +0.53 (8/9) | +0.70 (9/9) ✓ | +0.41 (6/9) | −0.38 (3/9) | +0.12 (6/9) |
| BDT<sub>L+UW</sub> − BDT<sub>G+UW</sub> (new) | +0.23 (9/9) ✓ | +0.27 (6/9) | +0.29 (7/9) | +0.65 (9/9) ✓ | +0.02 (4/9) | +1.11 (9/9) ✓ |

### 2.3 Uncertainty weighting

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BDT<sub>L</sub> | +0.05 (6/9) | +0.03 (6/9) | −0.00 (5/9) | +0.32 (6/9) | +1.41 (8/9) | +1.89 (9/9) ✓ |
| BDT<sub>G+UW</sub> (new) − BDT<sub>G</sub> | +0.13 (8/9) | +0.28 (6/9) | +0.41 (9/9) ✓ | +0.07 (6/9) | +1.01 (8/9) | +0.90 (9/9) ✓ |
| BD<sub>TF+UW</sub> − BD<sub>TF</sub> | +0.02 (5/9) | −0.30 (4/9) | −0.22 (2/9) | +0.21 (4/9) | +0.10 (4/9) | −0.17 (3/9) |

### 2.4 Tempo supervision under uncertainty weighting

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BD<sub>TF+UW</sub> | +0.50 (9/9) ✓ | +0.55 (9/9) ✓ | +0.73 (9/9) ✓ | +0.55 (7/9) | +0.53 (6/9) | +1.46 (8/9) |
| BDT<sub>G+UW</sub> (new) − BD<sub>TF+UW</sub> | +0.27 (6/9) | +0.28 (6/9) | +0.44 (9/9) ✓ | −0.11 (4/9) | +0.51 (6/9) | +0.35 (6/9) |

### 2.5 Tempo filtering and the published model

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BD<sub>TF</sub> − BD (*Beat This!*, published weights) | +0.02 (5/9) | +1.50 (9/9) ✓ | +0.66 (8/9) | −0.40 (3/9) | +0.28 (5/9) | +0.98 (8/9) |
| BDT<sub>L+UW</sub> − BD (*Beat This!*, published weights) | +0.55 (9/9) ✓ | +1.75 (9/9) ✓ | +1.16 (9/9) ✓ | +0.36 (6/9) | +0.91 (7/9) | +2.27 (9/9) ✓ |

## 3. Gains by tempo variation within a track

**How a track's tempo variation is measured**

- Every four consecutive annotated beats give a tempo anchor, τ = 180 / (b<sub>i+3</sub> − b<sub>i</sub>) BPM.
- A track's tempo variation is the spread of its anchors: the 90th percentile divided by the 10th percentile, minus one.

**How the tracks are split**

- The threshold is 2.59 %, the median over the 18-dataset training pool.
- Steady: 660 GTZAN tracks with variation below 2.59 %.
  - Median 0.99 %; 10th–90th percentile 0.40–2.07 %.
  - At 120 BPM, a median steady track has its faster anchors about 1.2 BPM above its slower ones.
- Varying: 333 tracks with variation of 2.59 % or more.
  - Median 4.63 %; 10th–90th percentile 2.90–14.39 %; maximum 159.6 %.
  - At 120 BPM, a median varying track has its faster anchors about 5.6 BPM above its slower ones.

**BDT<sub>L+UW</sub> − BD<sub>TF</sub> in each group** (difference of the means, seed pairs favouring BDT<sub>L+UW</sub> out of 9):

| Tracks | n | Beat F1 | Beat CMLt | Beat AMLt | Downbeat F1 | Downbeat CMLt | Downbeat AMLt |
|---|---|---|---|---|---|---|---|
| Steady | 660 | +0.18 (6/9) | −0.37 (3/9) | +0.25 (7/9) | +0.77 (7/9) | +0.52 (5/9) | +1.00 (9/9) ✓ |
| Varying | 333 | +1.21 (9/9) ✓ | +1.49 (8/9) | +1.01 (8/9) | +0.72 (8/9) | +0.84 (6/9) | +1.88 (8/9) |

- Steady tracks: downbeat AMLt rises with every seed pair.
- Varying tracks: all six metrics rise; beat F1 rises with every seed pair.

## 4. Eight-fold cross-validation (corrected Table 2)

The BDT<sub>L+UW</sub> row of Table 2 in the submitted paper was affected by an error in an earlier computation. The corrected table is below; the BD<sub>TF</sub> row is unchanged.

- **Values:** averaged over all tracks of the 18-dataset pool (downbeats: the 16 datasets with downbeat annotations) and over its 473 ASAP performances (%). **Bold**: the better value of the two systems.

| Data | System | Beat F1 | Beat CMLt | Beat AMLt | Downbeat F1 | Downbeat CMLt | Downbeat AMLt |
|---|---|---|---|---|---|---|---|
| Pool | BD<sub>TF</sub> | 89.36 | 79.80 | 87.47 | 86.23 | 74.27 | 81.14 |
| Pool | BDT<sub>L+UW</sub> | **89.45** | **79.98** | **88.11** | **86.27** | **74.85** | **81.93** |
| ASAP | BD<sub>TF</sub> | 75.84 | 50.94 | 59.85 | 61.42 | 25.07 | 46.14 |
| ASAP | BDT<sub>L+UW</sub> | **77.26** | **54.02** | **63.15** | **61.65** | **25.19** | **46.21** |

**ASAP, fold-level test.** Each of the eight folds gives one paired difference per metric. The test is the exact two-sided Wilcoxon signed-rank test over the eight folds; p = 0.008 is the smallest value it can reach with eight folds.

| ASAP | Beat F1 | Beat CMLt | Beat AMLt | Downbeat F1 | Downbeat CMLt | Downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BD<sub>TF</sub> | +1.42 | +3.08 | +3.30 | +0.23 | +0.13 | +0.07 |
| Folds where BDT<sub>L+UW</sub> is higher | 8/8 | 8/8 | 8/8 | 5/8 | 3/8 | 5/8 |
| p | 0.008 | 0.008 | 0.008 | 0.46 | 0.74 | 0.74 |

- Beat tracking on ASAP improves in every fold for all three metrics.
- The downbeat differences are not significant: both systems track ASAP downbeats at the same level.

## 5. Tracks outside 30–240 BPM

### 5.1 Training tracks excluded by the tempo filter

**Rule**

- A training track is excluded when any of its tempo anchors τ (Section 3) lies outside 30–240 BPM.
- Test sets, including GTZAN, are never filtered.

**Counts**

- *Beat This!* single split: 257 of the 4,001 training tracks and 40 of the 556 validation tracks are out of range.
- One more training track has an empty beat file (`beatles_10_CD2_The_Beatles_12_Revolution_9`) and is skipped by the data loader. This leaves 3,743 training tracks.
- Cross-validation drops the 297 out-of-range tracks from the training folds only.

**Files**

- [`excluded_tracks/excluded_tracks.tsv`](excluded_tracks/excluded_tracks.tsv): dataset, track, single-split part.
- [`excluded_tracks/excluded_tracks_detail.tsv`](excluded_tracks/excluded_tracks_detail.tsv): where each track leaves the range.

| Column | Meaning |
|---|---|
| `beats`, `anchors` | annotated beats; tempo anchors (beats − 3) |
| `anchors_below_30`, `anchors_above_240` | anchors outside the range on each side |
| `median_anchor_bpm` | median anchor tempo of the track |
| `lowest_anchor_bpm`, `lowest_window_start_s`, `lowest_window_end_s` | slowest anchor and its four-beat window (s) |
| `highest_anchor_bpm`, `highest_window_start_s`, `highest_window_end_s` | fastest anchor and its four-beat window (s) |
| `shortest_ibi_s`, `shortest_ibi_bpm`, `shortest_ibi_beat_a_s`, `shortest_ibi_beat_b_s` | shortest inter-beat interval, 60/IBI, and its two beat times |
| `longest_ibi_s`, `longest_ibi_bpm`, `longest_ibi_beat_a_s`, `longest_ibi_beat_b_s` | longest inter-beat interval, 60/IBI, and its two beat times |

**What the list contains:** two kinds of tracks, so out of range does not always mean wrongly annotated.

- **Local problems.** 56 tracks have a single anchor out of range. Examples:
  - `asap/Beethoven_Piano_Sonatas_23-1_Yi02M`: two beats 2 ms apart (553.064 s and 553.066 s; 60/IBI = 30,714 BPM).
  - `rwc/rwc_classical_CD1_05`: 115 s between two beats (471.94 s and 587.04 s; 0.52 BPM).
- **Whole tracks outside the range.** In 16 tracks every anchor is out of range:
  - fast jazz annotated at 260–316 BPM;
  - `groove_midi` performances at 290 and 324 BPM;
  - two `hainsworth` tracks at 265 BPM;
  - slow movements annotated at 14–24 BPM.
- **By side:** 167 tracks fall only below 30 BPM, 96 only above 240 BPM, 34 on both sides.

### 5.2 GTZAN tracks outside the same range

GTZAN is not filtered. The same rule finds 23 of the 993 tracks out of range; they are listed in [`gtzan/out_of_range_detail.tsv`](gtzan/out_of_range_detail.tsv), with the same columns. Tracks are named here as in GTZAN (`blues.00045`); the file uses the annotation file names (`gtzan_blues_00045`).

- 22 tracks have anchors above 240 BPM. In six of them every anchor is above 240 BPM: `blues.00045`, `country.00034`, `metal.00027`, `metal.00054`, `pop.00043`, `reggae.00012`.
- The fastest anchor is 393.9 BPM, in `jazz.00031` (23.91–24.36 s; shortest IBI 0.142 s at 24.05 s).
- One track has anchors below 30 BPM: `classical.00080`, 20.3 BPM over 9.75–18.60 s (longest IBI 2.95 s).

## 6. GTZAN annotation notes

We listened to GTZAN tracks and list here only the problems that the data confirm as annotation errors.

- **Duplicated recording.** `pop.00067` and `pop.00071` are the same recording: their spectrograms correlate at 1.000 without any shift, and their beat annotations are identical.
- **Beats missing at the start or end.** The annotation leaves out beats while the music continues. BDT<sub>L+UW</sub> and *Beat This!* (three seeds each, six runs) place a beat where the annotated beat grid continues:
  - `blues.00009`: no beat after 28.60 s. All six runs place a beat at 29.34 s, 13 ms from the continued grid.
  - `country.00021`: no beat after 29.15 s. All six runs place a beat at 29.66–29.68 s, 16–36 ms from the continued grid.
  - `country.00016`: no beat before 0.62 s, where the grid continues at 0.34 s and 0.05 s. All six runs place a beat at 0.06–0.10 s.
  - `country.00035`: no beat before 0.47 s, where the grid continues at 0.16 s. Five of the six runs place a beat at 0.20–0.22 s, within 57 ms of the continued grid.
