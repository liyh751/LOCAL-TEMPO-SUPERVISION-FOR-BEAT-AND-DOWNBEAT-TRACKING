# Local-Tempo Supervision for Beat and Downbeat Tracking

This repository accompanies our ICASSP 2027 submission. A frame-level local-tempo trajectory is derived from the beat annotations themselves and learned jointly with beat and downbeat by a linear head on the shared features of *Beat This!*; uncertainty weighting (UW) balances the three losses. The tempo head is used only in training: inference is the unchanged *Beat This!* peak picking, and no extra annotation is needed.

Currently released:

- full GTZAN results for every configuration, per seed, with the seed-level tests, including an excerpt-level configuration with uncertainty weighting (BDT<sub>G+UW</sub>) trained after submission;
- the training tracks excluded by the tempo filter, with the beats that put each track outside the range.

The training code and the tempo targets will be released with the final version of the paper.

## Results on GTZAN

GTZAN (993 tracks) is never used for training or model selection. BD uses the three published *Beat This!* checkpoints. Every other row was trained by us with seeds 0, 1 and 2, and each seed's checkpoint is selected on the validation set. Inference uses the native *Beat This!* pipeline (1500-frame chunks, border 6, peak picking); metrics are from `mir_eval` (first 5 s trimmed, ±70 ms). Values are the mean ± sample SD over the three seeds (%).

| System | Beat F1 | Beat CMLt | Beat AMLt | Downbeat F1 | Downbeat CMLt | Downbeat AMLt |
|---|---|---|---|---|---|---|
| BD (*Beat This!*, published weights) | 89.1 ± 0.4 | 79.8 ± 0.7 | 89.8 ± 0.5 | 78.3 ± 0.5 | 67.2 ± 1.0 | 79.1 ± 0.7 |
| BD<sub>TF</sub> | 89.1 ± 0.3 | 81.3 ± 0.8 | 90.5 ± 0.3 | 77.9 ± 0.8 | 67.5 ± 1.0 | 80.1 ± 0.2 |
| BD<sub>TF+UW</sub> | 89.2 ± 0.4 | 81.0 ± 0.7 | 90.3 ± 0.1 | 78.1 ± 0.4 | 67.6 ± 0.1 | 79.9 ± 0.9 |
| BDT<sub>G</sub> | 89.3 ± 0.1 | 81.0 ± 0.3 | 90.3 ± 0.4 | 77.9 ± 0.2 | 67.1 ± 0.3 | 79.4 ± 0.1 |
| BDT<sub>G+UW</sub> (new) | 89.4 ± 0.1 | 81.3 ± 0.6 | 90.7 ± 0.2 | 78.0 ± 0.2 | 68.1 ± 0.7 | 80.3 ± 0.3 |
| BDT<sub>L</sub> | 89.6 ± 0.2 | 81.5 ± 0.5 | 91.0 ± 0.3 | 78.3 ± 0.6 | 66.7 ± 1.1 | 79.5 ± 0.8 |
| BDT<sub>L+UW</sub> | 89.7 ± 0.1 | 81.6 ± 0.1 | 91.0 ± 0.2 | 78.6 ± 0.4 | 68.1 ± 0.5 | 81.4 ± 0.7 |

*Seed 2 of BDT<sub>G+UW</sub> is currently selected among its first 148 of 150 epochs; its last two epochs are still training, and this row will be updated when they finish.*

BD<sub>TF</sub>: *Beat This!* retrained on the tempo-filtered data, on which all other rows are trained. T: tempo head with an excerpt-level (G) or frame-level (L) target. UW: uncertainty weighting. BDT<sub>G+UW</sub> is the BDT<sub>G</sub> configuration with UW switched on and nothing else changed.

**Seed-level comparisons.** Difference of the means (points). In parentheses: how many of the 3 × 3 seed pairs favour the first configuration. ✓ marks 9/9 (every seed of the first configuration above every seed of the second) and ✗ marks 0/9. For 9/9 or 0/9 the exact one-sided Mann–Whitney test gives p = 0.05, the smallest value attainable with three seeds. The p-values are not corrected for the number of comparisons.

**Against the baseline (each row trained on the same tempo-filtered data)**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BD<sub>TF</sub> | +0.53 (9/9) ✓ | +0.25 (6/9) | +0.50 (9/9) ✓ | +0.76 (7/9) | +0.63 (6/9) | +1.29 (9/9) ✓ |
| BDT<sub>L</sub> − BD<sub>TF</sub> | +0.48 (9/9) ✓ | +0.22 (6/9) | +0.51 (9/9) ✓ | +0.44 (6/9) | −0.78 (2/9) | −0.60 (1/9) |
| BDT<sub>G+UW</sub> (new) − BD<sub>TF</sub> | +0.29 (8/9) | −0.02 (4/9) | +0.22 (7/9) | +0.10 (5/9) | +0.61 (6/9) | +0.19 (7/9) |
| BDT<sub>G</sub> − BD<sub>TF</sub> | +0.16 (6/9) | −0.30 (3/9) | −0.19 (3/9) | +0.03 (4/9) | −0.39 (3/9) | −0.71 (0/9) ✗ |
| BD<sub>TF+UW</sub> − BD<sub>TF</sub> | +0.02 (5/9) | −0.30 (4/9) | −0.22 (2/9) | +0.21 (4/9) | +0.10 (4/9) | −0.17 (3/9) |

**Target granularity (frame-level vs. excerpt-level tempo)**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L</sub> − BDT<sub>G</sub> | +0.32 (9/9) ✓ | +0.53 (8/9) | +0.70 (9/9) ✓ | +0.41 (6/9) | −0.38 (3/9) | +0.12 (6/9) |
| BDT<sub>L+UW</sub> − BDT<sub>G+UW</sub> (new) | +0.23 (9/9) ✓ | +0.27 (6/9) | +0.29 (7/9) | +0.65 (9/9) ✓ | +0.02 (4/9) | +1.11 (9/9) ✓ |

**Uncertainty weighting**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BDT<sub>L</sub> | +0.05 (6/9) | +0.03 (6/9) | −0.00 (5/9) | +0.32 (6/9) | +1.41 (8/9) | +1.89 (9/9) ✓ |
| BDT<sub>G+UW</sub> (new) − BDT<sub>G</sub> | +0.13 (8/9) | +0.28 (6/9) | +0.41 (9/9) ✓ | +0.07 (6/9) | +1.01 (8/9) | +0.90 (9/9) ✓ |
| BD<sub>TF+UW</sub> − BD<sub>TF</sub> | +0.02 (5/9) | −0.30 (4/9) | −0.22 (2/9) | +0.21 (4/9) | +0.10 (4/9) | −0.17 (3/9) |

**Tempo supervision under uncertainty weighting**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BD<sub>TF+UW</sub> | +0.50 (9/9) ✓ | +0.55 (9/9) ✓ | +0.73 (9/9) ✓ | +0.55 (7/9) | +0.53 (6/9) | +1.46 (8/9) |
| BDT<sub>G+UW</sub> (new) − BD<sub>TF+UW</sub> | +0.27 (6/9) | +0.28 (6/9) | +0.44 (9/9) ✓ | −0.11 (4/9) | +0.51 (6/9) | +0.35 (6/9) |

**Tempo filtering and the published model**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BD<sub>TF</sub> − BD (*Beat This!*, published weights) | +0.02 (5/9) | +1.50 (9/9) ✓ | +0.66 (8/9) | −0.40 (3/9) | +0.28 (5/9) | +0.98 (8/9) |
| BDT<sub>L+UW</sub> − BD (*Beat This!*, published weights) | +0.55 (9/9) ✓ | +1.75 (9/9) ✓ | +1.16 (9/9) ✓ | +0.36 (6/9) | +0.91 (7/9) | +2.27 (9/9) ✓ |

Per-seed values and selected epochs: [`results/gtzan_per_seed.csv`](results/gtzan_per_seed.csv).

### Gains by tempo variation within a track (exploratory)

- **Tempo variation of a track:** the spread of its four-beat anchor tempi, i.e. the 90th divided by the 10th percentile, minus one.
- **Steady vs. varying:** tracks are split at the median of the training pool, 2.6 %. This gives 660 steady GTZAN tracks and 333 with tempo variation.
- **Difficulty:** tracks with tempo variation are also harder to track. Each group is therefore split again by difficulty, measured by the published *Beat This!* model (neither of the two models compared): the harder and the easier half of GTZAN by its beat F1.

BDT<sub>L+UW</sub> − BD<sub>TF</sub>, difference of the means (seed pairs favouring BDT<sub>L+UW</sub>):

| Tracks | n | Beat F1 | Beat AMLt | Downbeat F1 | Downbeat AMLt |
|---|---|---|---|---|---|
| Steady | 660 | +0.18 (6/9) | +0.25 (7/9) | +0.77 (7/9) | +1.00 (9/9) |
| With tempo variation | 333 | +1.21 (9/9) | +1.01 (8/9) | +0.72 (8/9) | +1.88 (8/9) |
| Steady, harder half | 253 | +0.58 (6/9) | +0.68 (7/9) | +1.81 (7/9) | +1.63 (8/9) |
| With tempo variation, harder half | 244 | +1.71 (9/9) | +1.36 (8/9) | +0.58 (7/9) | +1.58 (7/9) |
| Steady, easier half | 407 | −0.07 (4/9) | −0.02 (3/9) | +0.13 (4/9) | +0.60 (7/9) |
| With tempo variation, easier half | 89 | −0.15 (3/9) | +0.02 (5/9) | +1.13 (7/9) | +2.68 (8/9) |

- **Harder half:** the beat F1 gain is about three times larger on tracks with tempo variation than on steady tracks. Without the classical genre it is +1.22 (9/9) against +0.50 (6/9).
- **Easier half:** beat F1 does not change in either group.
- **Downbeat AMLt** rises in all four groups.
- **Finer split into thirds:** the hardest third shows the same pattern and the middle third does not.

## Training tracks excluded by the tempo filter

Each four-beat window of the beat annotations gives a tempo anchor τ<sub>i</sub> = 180 / (b<sub>i+3</sub> − b<sub>i</sub>) BPM. A track is excluded from training when any anchor lies outside 30–240 BPM. Test sets, including GTZAN, are never filtered.

- In the *Beat This!* single split, 257 of the 4,001 training tracks and 40 of the 556 validation tracks are out of range. Together with one track whose beat file is empty (`beatles_10_CD2_The_Beatles_12_Revolution_9`, skipped by the data loader), this leaves 3,743 training tracks.
- Cross-validation folds drop the 297 out-of-range tracks from training folds only.
- [`excluded_tracks/excluded_tracks.tsv`](excluded_tracks/excluded_tracks.tsv): dataset, track, single-split part.
- [`excluded_tracks/excluded_tracks_detail.tsv`](excluded_tracks/excluded_tracks_detail.tsv): where each track leaves the range.

| Column | Meaning |
|---|---|
| `beats`, `anchors` | annotated beats; four-beat anchors (beats − 3) |
| `anchors_below_30`, `anchors_above_240` | anchors outside the range on each side |
| `median_anchor_bpm` | median anchor tempo of the track |
| `lowest_anchor_bpm`, `lowest_window_start_s`, `lowest_window_end_s` | slowest anchor and its four-beat window (s) |
| `highest_anchor_bpm`, `highest_window_start_s`, `highest_window_end_s` | fastest anchor and its four-beat window (s) |
| `shortest_ibi_s`, `shortest_ibi_bpm`, `shortest_ibi_beat_a_s`, `shortest_ibi_beat_b_s` | shortest inter-beat interval, 60/IBI, and its two beat times |
| `longest_ibi_s`, `longest_ibi_bpm`, `longest_ibi_beat_a_s`, `longest_ibi_beat_b_s` | longest inter-beat interval, 60/IBI, and its two beat times |

The list mixes two kinds of tracks, so out of range does not always mean wrongly annotated:

- **Local problems.** 56 tracks have a single anchor out of range. Examples:
  - In `asap/Beethoven_Piano_Sonatas_23-1_Yi02M`, two beats lie 2 ms apart (553.064 s and 553.066 s, 60/IBI = 30,714 BPM).
  - In `rwc/rwc_classical_CD1_05`, 115 s pass between two beats (471.94 s and 587.04 s, 0.52 BPM).
- **Whole tracks outside the range.** In 16 tracks every anchor is out of range:
  - fast jazz annotated at 260–316 BPM;
  - `groove_midi` performances at 290 and 324 BPM;
  - two `hainsworth` tracks at 265 BPM;
  - slow movements annotated at 14–24 BPM.

  These reflect the beat level chosen by the annotation, or tempi outside the range a listener follows as a beat.

Of the 297 tracks, 167 fall only below 30 BPM, 96 only above 240 BPM, and 34 on both sides.
