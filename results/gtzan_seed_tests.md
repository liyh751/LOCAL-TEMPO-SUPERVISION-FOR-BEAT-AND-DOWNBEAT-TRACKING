**Against the baseline (each row trained on the same tempo-filtered data)**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BD<sub>TF</sub> | +0.53 (9/9) ✓ | +0.25 (6/9) | +0.50 (9/9) ✓ | +0.76 (7/9) | +0.63 (6/9) | +1.29 (9/9) ✓ |
| BDT<sub>L</sub> − BD<sub>TF</sub> | +0.48 (9/9) ✓ | +0.22 (6/9) | +0.51 (9/9) ✓ | +0.44 (6/9) | -0.78 (2/9) | -0.60 (1/9) |
| BDT<sub>G+UW</sub> (new) − BD<sub>TF</sub> | +0.29 (8/9) | -0.02 (4/9) | +0.22 (7/9) | +0.10 (5/9) | +0.61 (6/9) | +0.19 (7/9) |
| BDT<sub>G</sub> − BD<sub>TF</sub> | +0.16 (6/9) | -0.30 (3/9) | -0.19 (3/9) | +0.03 (4/9) | -0.39 (3/9) | -0.71 (0/9) ✗ |
| BD<sub>TF+UW</sub> − BD<sub>TF</sub> | +0.02 (5/9) | -0.30 (4/9) | -0.22 (2/9) | +0.21 (4/9) | +0.10 (4/9) | -0.17 (3/9) |

**Target granularity (frame-level vs. excerpt-level tempo)**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L</sub> − BDT<sub>G</sub> | +0.32 (9/9) ✓ | +0.53 (8/9) | +0.70 (9/9) ✓ | +0.41 (6/9) | -0.38 (3/9) | +0.12 (6/9) |
| BDT<sub>L+UW</sub> − BDT<sub>G+UW</sub> (new) | +0.23 (9/9) ✓ | +0.27 (6/9) | +0.29 (7/9) | +0.65 (9/9) ✓ | +0.02 (4/9) | +1.11 (9/9) ✓ |

**Uncertainty weighting**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BDT<sub>L</sub> | +0.05 (6/9) | +0.03 (6/9) | -0.00 (5/9) | +0.32 (6/9) | +1.41 (8/9) | +1.89 (9/9) ✓ |
| BDT<sub>G+UW</sub> (new) − BDT<sub>G</sub> | +0.13 (8/9) | +0.28 (6/9) | +0.41 (9/9) ✓ | +0.07 (6/9) | +1.01 (8/9) | +0.90 (9/9) ✓ |
| BD<sub>TF+UW</sub> − BD<sub>TF</sub> | +0.02 (5/9) | -0.30 (4/9) | -0.22 (2/9) | +0.21 (4/9) | +0.10 (4/9) | -0.17 (3/9) |

**Tempo supervision under uncertainty weighting**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BDT<sub>L+UW</sub> − BD<sub>TF+UW</sub> | +0.50 (9/9) ✓ | +0.55 (9/9) ✓ | +0.73 (9/9) ✓ | +0.55 (7/9) | +0.53 (6/9) | +1.46 (8/9) |
| BDT<sub>G+UW</sub> (new) − BD<sub>TF+UW</sub> | +0.27 (6/9) | +0.28 (6/9) | +0.44 (9/9) ✓ | -0.11 (4/9) | +0.51 (6/9) | +0.35 (6/9) |

**Tempo filtering and the published model**

| Comparison | beat F1 | beat CMLt | beat AMLt | downbeat F1 | downbeat CMLt | downbeat AMLt |
|---|---|---|---|---|---|---|
| BD<sub>TF</sub> − BD (*Beat This!*, published weights) | +0.02 (5/9) | +1.50 (9/9) ✓ | +0.66 (8/9) | -0.40 (3/9) | +0.28 (5/9) | +0.98 (8/9) |
| BDT<sub>L+UW</sub> − BD (*Beat This!*, published weights) | +0.55 (9/9) ✓ | +1.75 (9/9) ✓ | +1.16 (9/9) ✓ | +0.36 (6/9) | +0.91 (7/9) | +2.27 (9/9) ✓ |

