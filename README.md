[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001260-blue)](https://doi.org/10.82901/nemar.nm001260)

# EEG Anesthesia Dataset (Yousefi et al., 2025)

BIDS derivative EEG conversion of DANDI:001285 (version `0.250110.2125`, `doi:10.48324/dandi.001285/0.250110.2125`, `CC-BY-4.0`).

## At a glance
- Participants: 1 subject (`sub-Subject001`, female) provided in DANDI:001285 (example session from the 10-volunteer study in Purdon et al., 2013, `doi:10.1073/pnas.1221180110`).
- Recordings: 1 BrainVision EEG recording (`task-propofol`, 64 channels at 250 Hz, 2.574 hours / 2,316,950 samples).
- Acquisition & preprocessing provenance: Per Purdon et al. (2013), EEGs were originally acquired at 5,000 Hz (bandwidth 0.016–1000 Hz, resolution 0.5 uV) on a 64-channel BrainVision MRI Plus system (Brain Products), then anti-alias filtered and downsampled upstream to 250 Hz, and deposited as the 250 Hz NWB `example_timeseries` series on DANDI:001285. Converted from `sub-Subject001/sub-Subject001.nwb` (`unit=microvolts` scaled by `1e-6` to Volts) using `mne-bids 0.20.0`. Channel names `EEG001`–`EEG064` reflect the unlabeled 64-channel matrix in the source NWB file; no event markers are present in the source NWB file.

## Task label key
- `task-propofol`: Propofol anesthesia induction and emergence protocol described in the DANDI:001285 record and Purdon et al. (2013) — 20-minute baseline EEG, stepwise increasing then decreasing propofol effect-site concentrations (each held for 14 minutes) while performing a yes-no behavioral task every 4 seconds, and a 20-minute post-infusion baseline (eyes closed). The DANDI:001285 record does not specify which exact portion of the protocol the 2.574 h (9,267.8 s) `example_timeseries` recording spans.

## Ethics
From the DANDI:001285 record description: "ten healthy, consenting volunteers aged 18–36 years participated in a study approved by the MGH Human Research Committee."
