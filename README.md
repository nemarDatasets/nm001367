[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001367-blue)](https://doi.org/10.82901/nemar.nm001367)

# An EEG Dataset of Neural Signatures in a Competitive Two-Player Game Encouraging Deceptive Behavior

## What this dataset is

BIDS (raw) EEG dataset: An EEG Dataset of Neural Signatures in a Competitive Two-Player Game Encouraging Deceptive Behavior. This deposit contains 24 participant(s); 46 EEG recording(s); task(s): DeceptionGame. Source record: https://doi.org/10.6084/m9.figshare.24760827.v3.
This is a BIDS conversion of the raw EEG recordings of the Figshare dataset "An EEG Dataset of Neural Signatures in a Competitive Two-Player Game Encouraging Deceptive Behavior" (doi:10.6084/m9.figshare.24760827.v3, version 3, CC-BY-4.0), described in Chen et al., Scientific Data 2024 (doi:10.1038/s41597-024-03234-y). Cite the source dataset and that paper.

## What was converted

Only `Raw.zip` of the source release was converted: 46 raw BrainVision recordings (138 files: `.eeg`, `.vhdr`, `.vmrk` per recording), direct outputs of the BrainVision recorder with no preprocessing applied upstream or in conversion. Signals are byte-identical copies; only header file references, the free-text header `[Comment]` sections and Comment device-status markers (removed), and marker-file segment dates (coarsened to month) were adjusted for BIDS and privacy. The recordings total 64.72 hours measured from the BrainVision headers at 500 Hz. Each recording's header lists 32 channels (31 EEG and 1 EOG, in each `channels.tsv`, labels and order as recorded; a few headers order the occipital labels differently); the paper describes the montage as 30 electrodes per player, and the header channels are retained as recorded.

Not converted: `Preprocessed.zip` and `OneDCNN.zip` (preprocessed derivative epochs and 1D-CNN classification data), the behavioural log and trigger timestamp archive (text logs), the upstream `readme.txt`, and the participant information workbook. They remain available from the source release.

## Participants, task and labels

The dataset contains 24 participants, the 12 pairs (N = 24) stated by the source record and paper. Each participant was recorded in both roles of the game where the source provides the recording: 46 of the 48 role recordings are present upstream (23 player-role and 23 observer-role recordings; twenty-two of them have both role recordings and two of them have one role recording each).

- `task-DeceptionGame`: the single task of every recording, the competitive two-player card game named by the paper ("EEG-monitored competitive, two-player card game designed to elicit authentic deception behavior"), with instructed truth, instructed lie, spontaneous truth and spontaneous lie conditions.
- `acq-Player` / `acq-Observer`: the participant's role in that recording, exactly as stated in the source filenames (`Player_subNN` / `Observer_subNN`).

No session or run entity is used: the flat source `Raw/` folder and filenames state none, and the source does not assign individual files to its two sessions (roles were swapped for a second session), so no session label is inferred from file order.

Events in each `_events.tsv` come from the Stimulus markers of that recording's own BrainVision `.vmrk` file (New Segment and Comment markers are not event rows); marker meanings beyond the recorded codes are not documented upstream and are listed as such in `task-DeceptionGame_events.json`.

## Licence and ethics

Licence: CC-BY-4.0, as recorded for doi:10.6084/m9.figshare.24760827.v3 (DataCite rights cc-by-4.0); see `LICENSE`.

Ethics: The experiment was conducted in accordance with the tenets of the Declaration of Helsinki and received IRB approval with the number KUIRB-2019-0043-01. Written informed consent was obtained from all participants, as stated in the paper.

## Citation and contact

yiyu chen, Christian Wallraven, Siamac Fazli. "An EEG Dataset of Neural Signatures in a Competitive Two-Player Game Encouraging Deceptive Behavior". https://doi.org/10.6084/m9.figshare.24760827.v3. This deposit is a signal-identical BIDS conversion of that release.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-08)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The experiment was conducted in accordance with the tenets of the Declaration of Helsinki and received IRB approval with the number KUIRB-2019-0043-01.

## At a glance

- 24 participant(s); 46 EEG recording(s); task(s): DeceptionGame; sampling 500.0 Hz (conversion is signal-identical; details in Conversion above).
