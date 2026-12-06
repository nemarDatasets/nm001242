# Raw data of the antisaccade task in healthy volunteers (EEG, eyetracking, vegetatics)

## Overview

Continuous 500 Hz 63-channel scalp electroencephalography (EEG) and two peripheral autonomic ("vegetatics") channels (`blood_pressure` finger pulse photoplethysmography and `GSR` electrodermal conductance) recorded from 30 right-handed healthy adult/late-adolescent volunteers (`sub-CTRL01` through `sub-CTRL30`; upstream participant table age range `17–39` years, mean `22.47` years, `13 M / 17 F`, where one participant is recorded at age `17` vs `18–39`, mean `22.5` summarized in Liaukovich et al., 2025 Section 2.1) performing an affective overlap antisaccade paradigm, converted from BrainVision ASCII export to binary `IEEE_FLOAT_32` BrainVision BIDS-EEG format from version-pinned Mendeley Data v1 (`10.17632/h8xrwrmttj.1`; Khayrullina et al., 2024; Liaukovich et al., 2025).

## Scope and Repository Provenance

All 30 healthy volunteer participants in Mendeley Data v1 (sub-CTRL01 through sub-CTRL30) are present in this BIDS dataset.

Upstream participant codes combined Cyrillic-transliterated initials with birth day/month digits and were replaced 1-to-1 by sequential pseudonymous labels (`sub-CTRL01` through `sub-CTRL30`) to protect participant privacy. Demographic and psychometric scores (`age`, `sex`, `ybocs_total`, `ybocs_obsession`, `ybocs_compulsion`, `stai_anxiety`, `bdi_depression`, `bis_impulsivity`) from the upstream participant metadata table are preserved in `participants.tsv` (reconciling a single-digit code-suffix typo on row 30 across sheets while omitting raw participant codes). Upstream non-EEG ancillary files (`EYE1_control` trial-level saccade summary table exported from EyeLink Data Viewer, the demographic spreadsheet, and the methods text document) were excluded during BIDS conversion so this repository contains strictly continuous electrophysiological recordings (`DatasetType = "raw"`). The companion obsessive-compulsive disorder patient cohort from the same study is deposited separately at `10.17632/mvyd3bgjv7.1`.

## Acquisition Details

- **Amplifier and Cap**: 64-channel `Brain Products actiCHamp Plus` amplifier with `Easycap actiCAP snap` Ag/AgCl active electrodes arranged according to the extended 10-10 system (`SamplingFrequency = 500 Hz`, `PowerLineFrequency = 50 Hz`, online monopolar `EEGReference = "FCz"`, online hardware filter `0.05–70 Hz`, electrode impedances `< 10 kOhm`). Because `FCz` served as the online reference electrode, 63 active scalp EEG channels (`Fp1`..`F2`, in `µV`) are stored alongside two vegetative channels (`blood_pressure` typed `PPG` from a `BP-BM-50` finger pulse sensor on the right index finger, and `GSR` typed `GSR` from `BP-BM-50` sensors on the right middle and ring fingers, both recorded in `µV`; `65` total channels).
- **Task Structure**: Three affective overlap antisaccade blocks of 100 trials each (60 neutral white-circle fixation trials, 20 positive IAPS picture trials, and 20 negative IAPS picture trials per block; `9,000` `S 1` trial starts and `54436` total markers across the 30 recordings) were merged into one continuous file per participant upstream in BrainVision Analyzer 2.0. In `19` of the 30 participants (`includes_eyes_open_closed_baseline = "yes"` in `participants.tsv`), the continuous file contains eyes-open / eyes-closed resting markers (`S 6` / `S 7`) prior to the antisaccade blocks (note `20` upstream filenames carried the `_opened_closed_eyes` suffix, one of which contained only antisaccade markers); `11` participants (`includes_eyes_open_closed_baseline = "no"`) contain only antisaccade task markers.

## Observed Trigger Codes in `*_events.tsv`

- `R 1` -> `participant_response_R1` (`n = 1800`): Participant response marker R 1
- `R 3` -> `participant_response_R3` (`n = 109`): Participant/block control response marker R 3
- `R 4` -> `participant_response_R4` (`n = 90`): Participant/block control response marker R 4
- `R 7` -> `participant_response_R7` (`n = 5`): Participant response marker R 7
- `S 1` -> `trial_start` (`n = 9000`): Antisaccade trial start marker
- `S 3` -> `experiment_control_S3` (`n = 3`): Auxiliary block/session control marker S 3
- `S 6` -> `eyes_open_onset` (`n = 38`): Start of eyes-open resting interval (~30 s; two open/close cycles)
- `S 7` -> `eyes_closed_onset` (`n = 38`): Start of eyes-closed resting interval (~30 s; two open/close cycles)
- `S 10` -> `antisaccade_target_neutral` (`n = 5105`): Neutral condition peripheral target onset (800 ms, primary saccade outcome)
- `S 11` -> `fixation_neutral` (`n = 5400`): Central neutral white-circle fixation stimulus onset (700-1500 ms)
- `S 12` -> `overlap_neutral` (`n = 5400`): 200 ms overlap of neutral central circle and peripheral square
- `S 13` -> `antisaccade_cue_neutral_13` (`n = 127`): Neutral condition peripheral target onset recoded S 13
- `S 14` -> `feedback_window_neutral` (`n = 5400`): Post-target response/feedback window onset (neutral trial)
- `S 15` -> `black_screen_neutral_or_block_end` (`n = 5478`): 1000 ms inter-trial black screen onset (neutral) or resting block end
- `S 16` -> `neutral_marker_S16` (`n = 40`): Auxiliary neutral trial marker S 16
- `S 17` -> `antisaccade_cue_neutral_17` (`n = 169`): Neutral condition peripheral target onset recoded S 17
- `S 20` -> `antisaccade_target_positive` (`n = 1700`): Positive IAPS condition peripheral target onset (800 ms, primary saccade outcome)
- `S 21` -> `fixation_positive` (`n = 1800`): Central positive IAPS fixation picture onset (700-1500 ms)
- `S 22` -> `overlap_positive` (`n = 1800`): 200 ms overlap of positive IAPS picture and peripheral square
- `S 23` -> `antisaccade_cue_positive_23` (`n = 20`): Positive condition peripheral target onset recoded S 23
- `S 24` -> `feedback_window_positive` (`n = 1800`): Post-target response/feedback window onset (positive trial)
- `S 25` -> `black_screen_positive` (`n = 1800`): 1000 ms inter-trial black screen onset (positive trial)
- `S 26` -> `positive_marker_S26` (`n = 1`): Auxiliary positive trial marker S 26
- `S 27` -> `antisaccade_cue_positive_27` (`n = 80`): Positive condition peripheral target onset recoded S 27
- `S 30` -> `antisaccade_target_negative` (`n = 1672`): Negative IAPS condition peripheral target onset (800 ms, primary saccade outcome)
- `S 31` -> `fixation_negative` (`n = 1836`): Central negative IAPS fixation picture onset (700-1500 ms)
- `S 33` -> `antisaccade_cue_negative_33` (`n = 35`): Negative condition peripheral target onset recoded S 33
- `S 34` -> `feedback_window_negative` (`n = 1800`): Post-target response/feedback window onset (negative trial)
- `S 35` -> `black_screen_negative` (`n = 1797`): 1000 ms inter-trial black screen onset (negative trial)
- `S 37` -> `antisaccade_cue_negative_37` (`n = 93`): Negative condition peripheral target onset recoded S 37

## Ethics and Source Provenance

- **Ethics Approval** (`10.1016/j.ijpsycho.2024.112475`, Section 2.1): "The study was carried out in accordance with The Code of Ethics of the World Medical Association (Declaration of Helsinki) for experiments involving humans, and the Ethical committee of the Institute of Higher Nervous Activity and Neurophysiology of the Russian Academy of Sciences (IHNA & NPh RAS) approved the research protocols (№1 from 25.02.2021). Before the study, all participants provided written informed consent."
- **Source Dataset (version-pinned)**: https://data.mendeley.com/datasets/h8xrwrmttj/1 (`10.17632/h8xrwrmttj.1`, `CC-BY-4.0`)
- **Companion Publications**: https://doi.org/10.1016/j.ijpsycho.2024.112475 and https://doi.org/10.1016/j.ijpsycho.2023.08.009

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `nemar-digest neural-report` (`NeuralReport`).

