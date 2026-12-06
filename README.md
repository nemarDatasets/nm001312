# U-Limb: A multi-modal, multi-center database on arm motion control in healthy and post-stroke conditions (UP EEG/ECG/EMG cohort)

Raw BIDS BrainVision conversion of the University of Pisa (UP, Group A) EEG, ECG, and neck EMG subset from the U-Limb database (doi:10.7910/DVN/FU3QZ9, v4.0, CC0-1.0, Averta et al. 2021 doi:10.1093/gigascience/giab043).

## At a glance
- Participants: 39 healthy participants (sub-UPS02, sub-UPS04..sub-UPS37, sub-UPS39..sub-UPS42, matching the 39 EGI .mff recordings in UP/Data_EEG - ECG/MFF_files/).
- Recordings: 39 BrainVision recordings (task-upperlimb, 34.222 hours total, 500 Hz).
- Channels: 128-channel EGI HydroCel EEG plus Polygraph Input Box (PIB) neck EMG (EMG), ECG (ECG), and unused PIB/trigger lines typed as MISC per read_mff_files.m.
- Omitted upstream files: Kinematic .mat/.csv blocks and other centers (MHH, UZH, TUM, IMT, ETHZ) in doi:10.7910/DVN/FU3QZ9 are not included in this EEG/ECG/EMG deposit.

## Ethics
From Averta et al. (2021) (PMC8212873): "All participants gave written informed consent before the start of the experiment. Experiments performed at UP were approved by the Ethics Committee of the Area Vasta Nord-Ovest Toscana, Italy" (Table 1: Approval No. 1072-2016).

## Derivatives
- `derivatives/neuralreport/`: Sanitized single-file NeuralReport QC report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`) confirming 39/39 recordings (34.222 h at 500 Hz).
