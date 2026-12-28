[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002062-blue)](https://doi.org/10.82901/nemar.nm002062)

# Simultaneous EEG data with passive motor stimulus from preterm infants

This is a BIDS derivative dataset: the EEG signals were already preprocessed by the authors before release. It holds 15 EEG recordings from 15 preterm infants, recorded during fMRI while a robotic device passively moved the right wrist.

## Source

Converted from version 1 of the Figshare record https://doi.org/10.6084/m9.figshare.21280452.v1 (DOI 10.6084/m9.figshare.21280452.v1).

- Converted: the 15 EEGLAB recordings and, from the demographics table, sex, gestational age, postmenstrual age and postnatal age.
- Not converted: the MRI data archive, and the weight and head circumference columns of the demographics table.

The study is described in Poppe et al., "Neurophysiological basis of hemodynamic responses in the developing human brain before the time of normal birth", bioRxiv, https://doi.org/10.1101/2022.09.23.509234. The preprint reports 17 infants recruited and 13 analysed; the Figshare record contains EEG for 15, and all 15 are included here.

## Participants

`participants.tsv` lists 15 infants (`sub-01` to `sub-15`). Ages are given in the form used for preterm infants: weeks+days for gestational and postmenstrual age, days for postnatal age. `participants.json` defines each column.

## Task and acquisition

The task label is `wrist`, the name used in the upstream file names. Infants were scanned during natural sleep after feeding. An MR-compatible robotic device fitted to the right wrist delivered blocks of passive flexion-extension at 1 Hz. Each block lasted 7.5 to 10.5 s (5 to 7 fMRI volumes), with 21 to 24 s between blocks and up to 24 blocks.

EEG was recorded with neonatal 25-electrode caps connected to an MR-compatible system (EASYCAP and Brain Products GmbH), referenced to FCz. fMRI ran at the same time on a 3 Tesla Philips Achieva scanner (TR 1500 ms).

## Recordings

- One recording per infant, in BrainVision format, 5120.97 s (about 1.42 h) in total.
- Sampling rate: 512 Hz, as released. The upstream record does not give the original acquisition rate.
- An ECG channel is present in 14 recordings; `sub-13` has none.
- The number of EEG channels varies because electrodes with poor signal or bridged to the reference were removed upstream:
  - 16 EEG channels: sub-15
  - 17 EEG channels: sub-12
  - 18 EEG channels: sub-03, sub-06, sub-08, sub-11
  - 19 EEG channels: sub-01, sub-09, sub-13, sub-14
  - 20 EEG channels: sub-02, sub-04, sub-05, sub-07, sub-10
- Electrode positions are idealized template positions from the upstream files, not measured on the infants.

## Preprocessing done by the authors

Done in Analyzer 2 (Brain Products GmbH), as described in the Figshare record:

1. 0.2 Hz high-pass filter.
2. Exclusion of fMRI volumes with visible motion, then removal of the MR gradient artifact by subtracting a 25-TR sliding-window template.
3. 40 Hz low-pass and 50 Hz notch filters.
4. Removal of electrodes with poor signal or bridged to the reference (FCz).

The BIDS conversion changed the file format and names. The converted signals match the released EEGLAB files to within 0.001 microvolt.

## Events

The `*_events.tsv` files carry every marker of the upstream files. Labels are in `trial_type`; the `value` column is `n/a` throughout.

- `R128` (3244 markers) marks fMRI volumes, 1.5 s apart. Variants with a suffix (`R128_f`, `R128_M`, `R127_M` and similar) are kept as released; the suffixes are not explained upstream.
- `Sync On` (4225) and `Sync Off` (204) are `SyncStatus` markers in the upstream files. In most recordings they repeat every 1 or 2 s from start to end, including between stimulation blocks, so they should not be read as wrist movement onsets.
- `Bad Min-Max` (503), `Bad Gradient` (385), `Multiple` (60) and `Userdefined` (55) are intervals marked bad upstream.
- `boundary` (15) marks the start of each recording.
- The remaining labels are single free-text comments, mostly heart rate and oxygen saturation notes.

No marker is labelled as the start of a stimulation block.

## Ethics

From the preprint (https://doi.org/10.1101/2022.09.23.509234): "Informed parental consent was given prior to all data collection. The research methods conformed to the standards set by the Declaration of Helsinki and were approved by the National Research Ethics Committee (12/LO/1247)."

## Licence

CC-BY-4.0. The full text is in `LICENSE`.

## Directory layout

```
README, LICENSE, CHANGES, dataset_description.json
participants.tsv, participants.json
sub-XX/
  sub-XX_scans.tsv
  eeg/
    sub-XX_task-wrist_eeg.vhdr, .vmrk, .eeg, .json
    sub-XX_task-wrist_channels.tsv
    sub-XX_task-wrist_events.tsv, .json
    sub-XX_space-CapTrak_electrodes.tsv, .json
    sub-XX_space-CapTrak_coordsystem.json
derivatives/neuralreport/   (automated quality report)
```
