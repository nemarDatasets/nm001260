# EEG Anesthesia Dataset (Yousefi et al., 2025)

BIDS raw EEG conversion of DANDI:001285 (version `0.250110.2125`, `doi:10.48324/dandi.001285/0.250110.2125`, `CC-BY-4.0`).

## At a glance
- Participants: 1 subject (`sub-Subject001`, female) provided in DANDI:001285 (example session from the 10-volunteer study in Purdon et al., 2013, `doi:10.1073/pnas.1221180110`).
- Recordings: 1 BrainVision EEG recording (`task-propofol`, 64 channels at 250 Hz, 2.574 hours / 2,316,950 samples).
- Conversion: Converted from `sub-Subject001/sub-Subject001.nwb` (`acquisition/example_timeseries`, unit `microvolts` scaled by `1e-6` to Volts) using `mne-bids 0.20.0`. Channel names `EEG001`-`EEG064` reflect the unlabeled 64-channel matrix in the source NWB file. No event markers are present in the source NWB file.

## Ethics
From the DANDI:001285 record description: "ten healthy, consenting volunteers aged 18–36 years participated in a study approved by the MGH Human Research Committee."
