---
layout: project
title: "Paced-Breathing Respiratory Sinus Arrhythmia Study"
collection: projects
permalink: /projects/paced-breathing-rsa/
excerpt: "A custom analog ECG circuit, a modified Pan-Tompkins detection pipeline, and a paired statistical analysis showing that paced breathing at 6 breaths/min drives a large, frequency-locked increase in heart rate variability."
image: /assets/images/paced-breathing-rsa_circuit.png
order: 4
domain: "Bioinstrumentation"
date_label: "Nov 2026"
featured: false
result: "Paced breathing at 6 breaths/min raised heart-rate power at 0.1 Hz about 35&times; over spontaneous breathing (n = 8, p &lt; 0.001, d<sub>z</sub> = 5.463)."
role: "Designed and built the ECG front end, modified the QRS-detection pipeline, ran the statistics"
team: "2 people (BME course final project)"
tools: ["INA / op-amp analog design", "AgCl electrodes", "DAQ", "MATLAB", "Python", "Welch PSD", "Paired statistics"]
card: "Custom ECG circuit + HRV pipeline; 35&times; increase in RR power at 0.1 Hz (n = 8)."
---
## Project Overview

This project built the full pipeline needed to measure respiratory sinus arrhythmia (RSA) &mdash; the well-known coupling between breathing and heart rate &mdash; from scratch: a custom analog ECG acquisition circuit, a beat-detection algorithm, and the statistics to actually test the hypothesis. Working with a teammate for a BME final project, I designed and built an INA/op-amp-based ECG front end, collected real ECG data from 8 participants under three breathing conditions, and ran a Pan-Tompkins-style detection pipeline with my own modifications to get clean beat-to-beat timing out of noisy, motion-affected recordings.

The hypothesis: paced breathing at 6 breaths/min increases RSA &mdash; the heart-rate oscillation that tracks breathing &mdash; relative to both spontaneous breathing and a faster 15 breaths/min paced condition. Across all 8 participants, every primary comparison supported it, most with very large effect sizes (Cohen's d<sub>z</sub> up to 5.463).

![ECG and respiration acquisition circuit]({{ site.baseurl }}/assets/images/paced-breathing-rsa_circuit.png)

*The final ECG circuit: AgCl electrodes into an instrumentation amplifier, followed by a high-pass stage, a &times;25 gain stage, and a low-pass stage &mdash; no analog notch filter (see Design Decisions below).*

![The circuit built on a breadboard]({{ site.baseurl }}/assets/images/paced-breathing-rsa_breadboard.jpg)

*The schematic above, actually wired on the bench: three op-amp stages between the instrumentation amplifier output and the DAQ's analog input.*

## Objectives

- Design and build an analog ECG front end capable of resolving clean R-waves from skin electrodes
- Pace 8 participants' breathing at two fixed rates and record a spontaneous baseline for comparison
- Detect heartbeats reliably enough, even through motion artifact, to compute beat-to-beat (RR) interval timing
- Quantify RSA in both the time domain (RMSSD, SDNN) and frequency domain (RR-interval power at the breathing frequency)
- Test the hypothesis with proper paired statistics across participants, not just visual inspection

## Methods and Tools

- Analog circuit design: instrumentation amplifier (INA), op-amp high-pass/low-pass/gain stages, AgCl electrodes
- MATLAB and Python for signal processing and statistics
- FFT-based digital filtering (band-pass, notch) applied as a frequency-domain transfer function
- A modified Pan-Tompkins QRS-detection pipeline
- Welch power spectral density estimation on a resampled RR tachogram
- Paired t-test, Wilcoxon signed-rank test, and Cohen's d<sub>z</sub> effect size

## Design Decisions

I deliberately left the analog circuit without a notch filter and removed 60 Hz line noise digitally instead, after confirming the pipeline could isolate and remove it cleanly (the clearest way to prove a notch worked turned out to be plotting the *difference* between the before- and after-filter signals, which isolates exactly the component removed as a clean 60 Hz sinusoid). This kept the analog design simpler and let me compare two acquisition paths &mdash; a minimally filtered tap straight off the instrumentation amplifier versus the fully conditioned output &mdash; to see whether the extra analog stages were actually necessary. They agreed closely (heart rate r = 0.999, RMSSD r = 0.998 across all recordings), suggesting the minimally filtered signal alone, with digital cleanup, would have been sufficient.

## Signal Processing Pipeline

Beat detection followed the course-taught Pan-Tompkins method (band-pass filter, derivative, squaring, moving-window integration, adaptive thresholding) with two changes I found necessary on real data: the detection threshold fraction was lowered from the standard 0.35 to 0.20, since the stricter default missed beats whenever R-wave amplitude dipped during a breathing cycle, and a dedicated artifact mask was added before computing the adaptive threshold so a single large motion artifact couldn't inflate it and suppress real beat detection for the rest of the recording.

![Time-domain heart rate for one participant across all three conditions]({{ site.baseurl }}/assets/images/paced-breathing-rsa_timedomain.png)

*Raw, fully conditioned, and digitally notch-filtered ECG for one participant, showing the pipeline's effect at each stage.*

## Results

### Frequency-Locked RSA

Pacing breathing at a fixed rate concentrates heart-rate variability at that exact frequency. For one example participant, RR-interval power peaks sharply at 0.100 Hz under 6 breaths/min pacing and at 0.250 Hz under 15 breaths/min pacing &mdash; precisely the two paced rates expressed in Hz &mdash; while spontaneous breathing shows no such peak.

![RR-interval power spectral density across conditions]({{ site.baseurl }}/assets/images/paced-breathing-rsa_psd.png)

*RR-interval power spectrum for one participant, all three conditions overlaid. Dotted lines mark 0.100 Hz and 0.250 Hz.*

### Statistical Validation (n = 8)

| Measure | Comparison | Mean diff. (log<sub>10</sub>) | 95% CI | p (t-test) | p (Wilcoxon) | Cohen's d<sub>z</sub> |
|---|---|---|---|---|---|---|
| RR power @ 0.1 Hz | 6 bpm &minus; Spontaneous | 1.546 | [1.310, 1.783] | <0.001 | 0.008 | 5.463 |
| RR power @ 0.1 Hz | 6 bpm &minus; 15 bpm | 1.769 | [1.375, 2.163] | <0.001 | 0.008 | 3.757 |
| RMSSD | 6 bpm &minus; Spontaneous | 0.187 | [0.068, 0.306] | 0.007 | 0.023 | 1.317 |
| SDNN | 6 bpm &minus; Spontaneous | 0.260 | [0.144, 0.377] | 0.001 | 0.016 | 1.867 |
| RR power @ 0.25 Hz | 15 bpm &minus; Spontaneous | 0.979 | [0.574, 1.385] | <0.001 | 0.008 | 2.020 |

Every primary comparison in the table above held up under both a paired t-test and a nonparametric Wilcoxon signed-rank test, with effect sizes well past the conventional "large" threshold (d<sub>z</sub> &ge; 0.8). RR power at 0.1 Hz increased by roughly 35.166&times; on average under 6 breaths/min pacing relative to spontaneous breathing, and the effect held in every one of the 8 participants individually &mdash; not just on average.

![Paired per-participant RSA power across conditions]({{ site.baseurl }}/assets/images/paced-breathing-rsa_paired.png)

*Log<sub>10</sub> RR power at 0.08&ndash;0.12 Hz for every participant across all three conditions. Every participant's line rises at 6 breaths/min and falls back at 15 breaths/min.*

## Limitations

The pipeline's threshold fraction and artifact-masking parameters were tuned on this dataset rather than fixed in advance, which risks some overfitting to these specific recordings; a held-out validation set would strengthen the generalizability claim. The sample is also modest (n = 8), and one participant's 15 breaths/min recording had enough motion artifact that only a reduced analysis window produced reliable beat detection.

## Key Skills Demonstrated

- Analog instrumentation design (INA/op-amp ECG front end)
- Biosignal acquisition from human participants
- Digital signal processing (FFT-based filtering, QRS/R-peak detection)
- Heart rate variability analysis in both time and frequency domains
- Paired statistical hypothesis testing and effect-size reporting

## Takeaways

The most useful part of this project was realizing, twice, that the textbook default wasn't right for this data: the course's Pan-Tompkins threshold missed real beats until I lowered it and added artifact masking, and a naive notch-filter comparison showed nothing until I thought to plot the difference signal instead of the raw before/after traces. Both fixes came from actually looking at the data rather than trusting the method as given, which is the same habit that made the final statistical result trustworthy rather than just visually plausible.
