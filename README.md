[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001134-blue)](https://doi.org/10.82901/nemar.nm001134)

# Concurrent bedside-camera and forehead-EEG recordings of REM sleep

## What this dataset is

Two nights of natural home sleep in one participant, recorded at the same time by a bedside infrared camera (lucidcode INSPEC) and a two-channel forehead EEG (CGX Patch, 500 Hz, with an accelerometer). This BIDS (raw) EEG deposit contains the EEG recordings only.

## Counts at a glance

- 2 BIDS subject folders: `sub-night1` and `sub-night2`. These are the two nights of the same self-experiment participant, labelled as separate subjects in this deposit.
- 2 sessions: `ses-1` (under `sub-night1`) and `ses-2` (under `sub-night2`).
- 2 EEG recordings, both EDF (`.edf`), both task `cgx`, one per session.
- 7 channels per recording: `AFz`, `Fp2`, `ImpAFz`, `ImpFp2`, `ACCX`, `ACCY`, `ACCZ`.
- Sampling rate: 500 Hz (500.0 in both sidecars).
- Duration: 26793.998 s (night 1) and 25785.998 s (night 2), about 14.6 h in total, from the sidecars.

The EEG channels are `AFz` and `Fp2`, each recorded against a reference at Fp1. `ImpAFz` and `ImpFp2` hold electrode impedance values in kOhm. `ACCX`, `ACCY` and `ACCZ` are the accelerometer. No EOG, EMG or ECG was recorded, and `TriggerChannelCount` is 0 in both sidecars.

## Events and markers

There are no `*_events.tsv` tables and no trigger channel in this deposit (`TriggerChannelCount` is 0). The camera's eye-movement counter is logged in the camera log files (`.LSD`), and the automatic sleep-staging output (30-second epochs, three scorers) is in separate files. Both are in the upstream record, not in this deposit: the logs are in its `data/` folder and the staging files in its `hypnograms/` folder. The upstream record states that the camera's cue triggers are not logged and were reconstructed from the counter in its analysis.

## Participants

`participants.tsv` lists `sub-night1` and `sub-night2`. `participants.json` describes the column. No demographic data was added.

## Source

Upstream record: Concurrent bedside-camera and forehead-EEG recordings of REM sleep, https://zenodo.org/records/23573704 (DOI 10.5281/zenodo.23573704, Zenodo version 1, CC-BY-4.0), retrieved 2026-12-05.

Associated preprint: Zenodo record 23912374 ("Contactless real-time detection of REM eye movements with a bedside infrared camera, recorded in parallel with forehead EEG: a feasibility study"), linked in dataset_description.json ReferencesAndLinks.

Citation: Coder, Michael Paul. "Concurrent bedside-camera and forehead-EEG recordings of REM sleep". https://zenodo.org/records/23573704

## What was converted

- The two EDF recordings of the upstream record, one BIDS recording per EDF file. The upstream EDF headers carry no real date or time. In this repository the `.edf` files are git-annex pointers; the recording bytes are fetched through git-annex, and their sizes match the upstream files.
- BIDS sidecars for each recording (`*_eeg.json`, `*_channels.tsv`), scans files per session, `participants.tsv` and `participants.json`.

## What was left out

The upstream record also holds, in aggregate: two camera log files, 130 camera snapshots, six sleep-staging files, analysis text output and one analysis patch file, four figures, a manifest, and a README. None of these are in this deposit; consult the upstream record for them.

A derived NeuralReport quality-control output, generated from the two recordings, is included in `derivatives/neuralreport/`. It is not part of the upstream record.

## Licence and ethics

- Licence: CC-BY-4.0, as declared in `dataset_description.json`. The `LICENSE` file carries the official NEMAR CC-BY-4.0 text.
- Ethics: recorded in `dataset_description.json` as "A self-experiment with no other participants, so no ethics review was sought."

## File layout

```
.bidsignore                                   BIDS ignore rules (code/, sourcedata/, derivatives/, .nemar/, .github/)
.gitattributes                                keeps derivatives/neuralreport/ files in git, not git-annex
.gitignore                                    ignores .nemar/
.github/workflows/bids-validation.yml         GitHub Actions workflow
.github/workflows/pr-merge.yml                GitHub Actions workflow
.github/workflows/version-check.yml           GitHub Actions workflow: dispatches the version check
.nemar/metadata.json                          NEMAR catalogue metadata
CHANGES                                       version history
LICENSE                                       CC-BY-4.0 licence text
README                                        this file
dataset_description.json                      BIDS dataset description
participants.json                             participants.tsv column description
participants.tsv                              subject list (sub-night1, sub-night2)
sub-night1/ses-1/sub-night1_ses-1_scans.tsv   scans list, session 1
sub-night1/ses-1/eeg/sub-night1_ses-1_task-cgx_eeg.edf         EEG recording, night 1 (EDF)
sub-night1/ses-1/eeg/sub-night1_ses-1_task-cgx_eeg.json        EEG sidecar, night 1
sub-night1/ses-1/eeg/sub-night1_ses-1_task-cgx_channels.tsv    channel description, night 1
sub-night2/ses-2/sub-night2_ses-2_scans.tsv   scans list, session 2
sub-night2/ses-2/eeg/sub-night2_ses-2_task-cgx_eeg.edf         EEG recording, night 2 (EDF)
sub-night2/ses-2/eeg/sub-night2_ses-2_task-cgx_eeg.json        EEG sidecar, night 2
sub-night2/ses-2/eeg/sub-night2_ses-2_task-cgx_channels.tsv    channel description, night 2
derivatives/neuralreport/README.md                    NeuralReport QC report summary
derivatives/neuralreport/dataset_description.json     derivative dataset description
derivatives/neuralreport/report.html                  NeuralReport QC report
derivatives/neuralreport/summary.json                 NeuralReport QC summary values
```
