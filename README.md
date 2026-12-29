[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001991-blue)](https://doi.org/10.82901/nemar.nm001991)

# cap32-ssvep — SSVEP calibration on a 32-channel dry-electrode cap

This EEG derivative contains 183 flicker epochs from three steady-state visual evoked potential (SSVEP) calibration sessions (`ses-01`, `ses-02`, `ses-04`) with one participant (session `ses-03`, 120 all-zero epochs / 240 s, was removed for being 100% flatline). The source saved 10 posterior channels from a 32-channel dry-electrode cap. The three retained recordings span 489 seconds (0.1358 hours).

## Source

[Twu31/cap32-ssvep on Hugging Face](https://huggingface.co/datasets/Twu31/cap32-ssvep/tree/8096d4bc410dee7b936ea2cfb4cb2016986f693d), revision `8096d4bc410dee7b936ea2cfb4cb2016986f693d`, by **Tianyao Wu** (HF handle `Twu31`, linked GitHub profile `https://github.com/twu3202`). The source distributes the recordings under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the author's [drone-control project](https://github.com/twu3202/EEG_SSVEP_Drone) for code and analysis. The [project license section](https://github.com/twu3202/EEG_SSVEP_Drone#license) distinguishes the CC BY 4.0 recordings from the MIT-licensed code.

Each of the four source NPZ files contributed one BrainVision recording. Session numbers follow the order of the source card's session table. The original archives, four companion JSON files and PDF analysis report remain at the source.

## File layout

The participant directory contains three retained session directories (`ses-01`, `ses-02`, `ses-04`). Each session has a scans table and an EEG directory with BrainVision data (`.eeg`), header (`.vhdr`) and marker (`.vmrk`) files. Trial timing is in the events table. The marker files have no event entries. The channel tables describe the electrodes and their quality flags.

## Task and timing

`task-ssvep` denotes calibration with flickering targets that represent drone commands. Each trial comprised a 1 s cue, a flicker window and 0.5 s of rest. The source saved only the flicker windows. The conversion joined them in trial order, so adjacent epochs are discontinuous. Event onsets refer to the joined signal. Each events table gives the command, zero-based target index, frequency and phase for each window. The source already accounts for a 0.14 s display latency.

| Session | Trials | Targets | Window (s) | Frequencies (Hz) |
|---|---:|---:|---:|---|
| ses-01 | 120 | 12 | 3 | 8.0 to 15.7 in steps of 0.7 |
| ses-02 | 3 | 1 | 3 | 8.0 |
| ses-04 | 60 | 4 | 2 | 8.57, 10, 12, 15 |

## Acquisition and conversion

The cap uses Texas Instruments ADS1299 converters and transmits samples over WiFi via UDP. The source identifies the converter but leaves the cap manufacturer, acquisition reference and power line frequency unspecified. The recorded channels are P7, P3, PZ, P4, P8, PO3, PO4, O1, OZ and O2.

Acquisition and deposited sampling rates are both nominally 250 Hz. The source describes unfiltered microvolt values without re-referencing. BrainVision stores each value multiplied by 10⁷ with a header resolution of 0.0000001 µV per unit. Release 1.0.1 corrected a header error that made values in 1.0.0 read a million times too large.

## Quality and limitations

- **`ses-03` was removed from this release** because every sample in its source array was zero (100% flatline). The three retained sessions (`ses-01`, `ses-02`, `ses-04`) total 489 seconds (0.1358 hours).
- Use the events column `reconstructed_fraction` to identify trials affected by UDP packet loss. It preserves the source `filled` fraction for every trial. Three trials in ses-01 have nonzero values (up to 5.33%).
- The author reports a sample clock running 3235 ppm fast and poor dry-electrode contact over the occiput.

## Ethics statement

The dataset card states, “Recordings are from a single consenting adult subject (the author).”

The only participant is the author, who states consent. The source names no ethics committee. No committee approval is claimed here, because this is a self-recording by the author.

## QC Note

Automated signal quality checking detected that `sub-01/ses-03/eeg/sub-01_ses-03_task-ssvep_eeg.vhdr` was 100% flatline (constant signal). It was removed in version 1.0.4, leaving the three clean sessions (`ses-01`, `ses-02`, `ses-04`).
