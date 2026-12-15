[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001674-blue)](https://doi.org/10.82901/nemar.nm001674)

# An open dataset for human SSVEPs in the frequency range of 1-60 Hz

This is a BIDS EEG derivative of the stimulus-locked EEG epochs in the pinned Figshare v1 release. It contains every downloadable EEG recording file in that release: 15 participant MAT files (`data_s1_64.mat` through `data_s15_64.mat`).

## Source and scope

Source dataset: [10.6084/m9.figshare.23641017.v1](https://doi.org/10.6084/m9.figshare.23641017.v1), version 1, licensed CC BY 4.0. The registry title above is reproduced verbatim. The exact release lists 16 files: 15 EEG MAT files and `Sub_score.mat`. The 15 EEG files were converted in full. The questionnaire-only `Sub_score.mat` was omitted because it contains no neurophysiological recording. The associated paper describes 30 participants, continuous EDF recordings, participant metadata, and electrode CSV files, but those items are not downloadable from this pinned v1 record; this derivative therefore contains only its 15 available EEG participants and makes no claim to include the unavailable half of the cohort or continuous recordings.

## Data state and conversion

The source MAT files contain pre-epoched data, so this dataset is a derivative. Each source matrix has dimensions 2 modulation depths × 64 channels × 5,140 samples × 60 frequencies × 12 blocks. The paper documents each epoch as 5.14 s (5.0 s visual stimulation plus 0.14 s after stimulus offset), and the deposited analysis code reads these matrices as 1,000 Hz data before an optional factor-four downsampling step. Values are therefore preserved at the deposited 1,000 Hz rate. The paper's preprocessing paragraph separately says epochs were downsampled to 250 Hz; that statement conflicts with the 5,140-sample deposited matrices, so no downsampling was applied here.

For each participant, epochs are concatenated without invented inter-trial gaps into four discontinuous BrainVision recordings, using the documented four-session frequency partition listed below. `task-ssvep` denotes the steady-state visual evoked potential task. `trial_type` values `lowdepth` and `highdepth` are the two upstream modulation-depth conditions. The upstream block and stimulus frequency are retained in `events.tsv`. The numeric EEG unit is not documented in the pinned record or paper, so `channels.tsv` reports `n/a`; stored numeric values are otherwise unchanged apart from float64-to-float32 casting.

## Session labels

The four labels preserve the upstream four-session frequency partition:

- `ses-freq1mod4`: 1, 5, 9, 13, 17, 21, 25, 29, 33, 37, 41, 45, 49, 53, 57 Hz
- `ses-freq2mod4`: 2, 6, 10, 14, 18, 22, 26, 30, 34, 38, 42, 46, 50, 54, 58 Hz
- `ses-freq3mod4`: 3, 7, 11, 15, 19, 23, 27, 31, 35, 39, 43, 47, 51, 55, 59 Hz
- `ses-freq4mod4`: 4, 8, 12, 16, 20, 24, 28, 32, 36, 40, 44, 48, 52, 56, 60 Hz

## Acquisition and processing provenance

The paper reports a Neuroscan Synamps2 system, 64 channels, vertex reference, 1,000 Hz acquisition, a built-in 50 Hz notch filter, and a 0.1-100 Hz acquisition band-pass. No additional filtering, re-referencing, artifact removal, or resampling was performed by this conversion.

## Ethics

The associated paper states exactly: "Every participant signed an informed consent form approved by the institution review board of Tsinghua University (NO. 20230058)."

## Coverage review

No source archives, MAT files, questionnaire data, documents, images, audio, participant crosswalks, or source-code files are shipped. All release-tree links in this README refer to files present in this dataset.
