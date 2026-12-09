# GTZAN: beats missing at the start or end

In these 4 tracks the beat annotation stops while the music goes on.
Each figure shows the recording next to the gap together with its annotation: the waveform, the mel spectrogram and the onset strength, with the annotated beats in blue and the annotated downbeats in orange.
Inside the gap (shaded), the dashed green lines continue the annotated grid with the track's median inter-beat interval (IBI).
At every continued grid position the onset strength has a peak 9–43 ms away, higher than 35–92% of the onset peaks at the annotated beats of the same track.
No model output is used.

| Track | No beat annotated | Continued grid | Nearest onset peak | Peak height (vs. peaks at annotated beats) |
|---|---|---|---|---|
| `blues.00009` | after 28.60 s (clip ends at 30.01 s) | 29.33 s | 29.31 s (−14 ms) | above 91% |
| `country.00021` | after 29.15 s (clip ends at 30.01 s) | 29.70 s | 29.65 s (−43 ms) | above 35% |
| `country.00016` | before 0.62 s | 0.34 s, 0.05 s | 0.34 s (+9 ms), 0.06 s (+11 ms) | above 92%, 63% |
| `country.00035` | before 0.47 s | 0.16 s | 0.20 s (+42 ms) | above 50% |

All 5 distances are within the ±70 ms tolerance of the beat F-measure.
In `country.00035`, the annotated beats lie about 40 ms before their onset peaks throughout the track (median over the 68 beats with a peak within 50 ms), so the 42 ms in the gap matches the rest of the track.

## blues.00009

![blues.00009, 24.10 to 30.01 s: waveform, mel spectrogram and onset strength with the annotated beats and downbeats. No beat is annotated after 28.60 s; the onset strength peaks at 29.31 s, next to the continued grid at 29.33 s.](blues.00009.png)

## country.00021

![country.00021, 24.65 to 30.01 s: waveform, mel spectrogram and onset strength with the annotated beats and downbeats. No beat is annotated after 29.15 s; the onset strength peaks at 29.65 s, next to the continued grid at 29.70 s.](country.00021.png)

## country.00016

![country.00016, 0 to 5.12 s: waveform, mel spectrogram and onset strength with the annotated beats and downbeats. No beat is annotated before 0.62 s; the onset strength peaks at 0.06 s and 0.34 s, next to the continued grid at 0.05 s and 0.34 s.](country.00016.png)

## country.00035

![country.00035, 0 to 4.97 s: waveform, mel spectrogram and onset strength with the annotated beats and downbeats. No beat is annotated before 0.47 s; the onset strength peaks at 0.20 s, 42 ms after the continued grid at 0.16 s, the same lag as at the annotated beats.](country.00035.png)

## How the figures are made

- **Audio and annotation:** the GTZAN recordings (22,050 Hz) and the GTZAN beat and downbeat annotations used in the paper.
- **Excerpt:** 4.5 s of annotated music next to the gap, plus the gap up to the start or end of the clip.
- **Mel spectrogram:** 1024-point FFT, hop of 110 samples (5 ms), 128 mel bands from 30 Hz to 11,025 Hz, shown over a 70 dB range. Nothing is drawn over it.
- **Onset strength:** spectral flux, the frame-to-frame increase of log(1 + 1000 · mel) summed over the bands, smoothed over 3 frames.
- **Onset peaks:** local maxima at least 80 ms apart. The peak at an annotated beat is the nearest peak within 50 ms of it. A negative distance means the peak comes before the continued grid position.
- **Continued grid:** the last annotated beat plus multiples of the track's median IBI (or the first annotated beat minus them), kept inside the clip.
