# cap32-ssvep — SSVEP calibration on a 32-channel dry-electrode cap

Steady-state visual evoked potential (SSVEP) calibration recordings from one subject, made for a drone-control project with a low-cost 32-channel dry-electrode cap (TI ADS1299, 250 Hz, WiFi/UDP). The dataset has 1 participant, 4 sessions and 4 EEG recordings with 10 channels each, 0.2025 hours in total. One of the four recordings, ses-03, contains only zeros (see Known problems).

## Source
- URL: https://huggingface.co/datasets/Twu31/cap32-ssvep
- Revision converted: 8096d4bc410dee7b936ea2cfb4cb2016986f693d. The source has no DOI.
- Author as named by the source: Twu31
- License: CC BY 4.0
- Code and analysis by the author: https://github.com/twu3202/EEG_SSVEP_Drone

## Task
The subject looked at flickering targets, each standing for a drone command. The source gives the trial structure as a 1.0 s cue, the flicker window, then 0.5 s of rest. Only the flicker windows are in the source files.

| Session | Source file | Trials | Targets | Window (s) | Frequencies (Hz) |
|---|---|---|---|---|---|
| ses-01 | ssvep_20260725_150031 | 120 | 12 | 3.0 | 8.0 to 15.7 in steps of 0.7 |
| ses-02 | ssvep_20260725_160927 | 3 | 1 | 3.0 | 8.0 |
| ses-03 | ssvep_20260725_164720 | 120 | 12 | 2.0 | 8.0 to 15.7 in steps of 0.7 |
| ses-04 | ssvep_20260725_171821 | 60 | 4 | 2.0 | 8.57, 10, 12, 15 |

The source states that all four sessions were recorded on the same day.

## Channels
P7, P3, PZ, P4, P8, PO3, PO4, O1, OZ and O2. The cap has 32 electrodes, but the source stored only these 10. The source describes the signals as raw microvolts, unfiltered and not re-referenced. It does not state the reference electrode or the power line frequency.

## Conversion
The source trials are already epoched. They were joined in their original order into one BrainVision file per session, so **time is not continuous across trial boundaries**: the cue and rest periods between trials are missing. Values are stored as source microvolts times 10^7, and the resolution in each `.vhdr` header (0.0000001 µV) restores the original microvolt values. Version 1.0.0 had the wrong resolution, which made its signals read 1,000,000 times too large. Each row of `events.tsv` marks the start of one trial and gives its target name, flicker frequency and phase.

## Known problems
- **ses-03 has no signal.** Every sample is zero in the source file ssvep_20260725_164720.npz. The source page says the signal is present, but the published file does not contain it. The recording is kept so that the dataset matches the source, and its channels are marked `bad`.
- In ses-01, 3 of 120 trials contain samples that the source reconstructed after lost network packets (at most 5.3 % of a trial).
- The source reports that the cap's sample clock runs 3235 ppm fast, that dry electrodes over the occipital area seat poorly, and that decoding was only just above chance.

## Not included
The PDF analysis report `docs/lowfreq_bias_report.pdf` (in Chinese) is available from the source.

## Ethics
The source contains no ethics committee or IRB approval statement, so no approval is recorded in `EthicsApprovals`. The source states: "Recordings are from a single consenting adult subject (the author). No clinical or identifying information is included."

## Quality control
`derivatives/neuralreport` holds an automated quality-control summary.
