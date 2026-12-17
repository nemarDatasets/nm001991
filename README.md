# cap32-ssvep — SSVEP calibration on a 32-channel dry-electrode cap

SSVEP calibration on a 32-channel dry-electrode cap (TI ADS1299, 250 Hz, WiFi/UDP) recorded for a drone-control project. This dataset contains four SSVEP calibration sessions from one subject on a low-cost 32-channel dry-electrode cap, but only 10 posterior channels were stored at record time (P7, P3, PZ, P4, P8, PO3, PO4, O1, OZ, O2). Signals are raw microvolts, unfiltered, not re-referenced, epoched trials concatenated into continuous recordings preserving real header values.

## Source
- Source ID: hf:twu31/cap32-ssvep
- URL: https://huggingface.co/datasets/Twu31/cap32-ssvep
- Title: cap32-ssvep — SSVEP calibration on a 32-channel dry-electrode cap
- Authors: Twu31 (HF)
- License: CC-BY-4.0

## Conversion
Each .npz file contains X (n_trials, 10, n_times) at fs=250 Hz raw microvolts. Converted each session into one continuous BrainVision file by concatenating trials in order, preserving sample values (IEEE_FLOAT_32). Events mark each trial onset with target name, frequency and phase from metadata. No fabrication of signals; real header sampling frequency 250 Hz and channel names from ch_names. File docs/lowfreq_bias_report.pdf omitted (cited in SourceDatasets and README) as it is a PDF analysis report.

## Sessions detail
- ssvep_20260725_150031: 120 trials, 12 targets, 3.0s window, 8.0-15.7Hz
- ssvep_20260725_160927: 3 trials, 1 target, 3.0s window (debug)
- ssvep_20260725_164720: 120 trials, 12 targets, 2.0s window
- ssvep_20260725_171821: 60 trials, 4 targets, 2.0s window

Omitted: docs/lowfreq_bias_report.pdf (analysis), .cache/huggingface/ (hub cache), JSON sidecars converted to events metadata.

Ethics: Single subject, no personal identifiers, public CC-BY-4.0 HF dataset.
