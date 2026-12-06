# U-Limb

Raw BIDS BrainVision conversion of the University of Pisa (UP, Group A) EEG, ECG, and neck EMG subset from the U-Limb database (`doi:10.7910/DVN/FU3QZ9`, v4.0, `CC0-1.0`, Averta et al. 2021 `doi:10.1093/gigascience/giab043`).

## At a glance
- Participants: 39 healthy participants (`sub-UPS02`, `sub-UPS04`..`sub-UPS37`, `sub-UPS39`..`sub-UPS42`, matching the 39 EGI `.mff` recordings in `UP/Data_EEG - ECG/MFF_files/`).
- Recordings: 39 BrainVision recordings (`task-upperlimb`, 34.222 hours total, 500 Hz).
- Channels: 128-channel EGI HydroCel EEG plus Polygraph Input Box (PIB) neck EMG (`EMG`), ECG (`ECG`), and unused PIB/trigger lines typed as `MISC` per `read_mff_files.m`.
- Omitted upstream files: Kinematic `.mat`/`.csv` blocks and other centers (`MHH`, `UZH`, `TUM`, `IMT`, `ETHZ`) in `doi:10.7910/DVN/FU3QZ9` are not included in this University of Pisa EEG/ECG/EMG deposit.

## Credits and contributor roles
- **Source dataset creators (18 creators credited on Harvard Dataverse `10.7910/DVN/FU3QZ9` v4.0, listed in `dataset_description.json` `Authors`):**
  - Giuseppe Averta (University of Pisa and Istituto Italiano di Tecnologia)
  - Federica Barontini (University of Pisa and Istituto Italiano di Tecnologia)
  - Vincenzo Catrambone (University of Pisa)
  - Sami Haddadin (Chair of Robotics Science and Systems Intelligence, Munich School of Roboticsand Machine Intelligence, Technical University Munich (TUM) D-80797, Munich, Germany)
  - Giacomo Handjaras (MoMiLab Research Unit, IMT School for Advanced Studies Lucca, Lucca,Italy)
  - Jeremia P. O. Held (Division of Vascular Neurology and Neurorehabilitation, Department of Neu-rology, University of Zurich and University Hospital Zurich, Zurich, Switzerland)
  - Tingli Hu (Chair of Robotics Science and Systems Intelligence, Munich School of Roboticsand Machine Intelligence, Technical University Munich (TUM) D-80797, Munich, Germany)
  - Eike Jakubowitz (Laboratory for Biomechanics and Biomaterials (LBB), Department of Orthopaedic Surgery, Hannover Medical School, Hannover, Germany)
  - Christoph Kanzler (Rehabilitation Engineering Laboratory, Institute of Robotics and Intelligent Systems, Department of Health Sciences and Technology, ETH Zurich, Switzerland)
  - Johannes Kühn (Chair of Robotics Science and Systems Intelligence, Munich School of Roboticsand Machine Intelligence, Technical University Munich (TUM) D-80797, Munich, Germany)
  - Olivier Lambercy (Rehabilitation Engineering Laboratory, Institute of Robotics and Intelligent Systems, Department of Health Sciences and Technology, ETH Zurich, Switzerland)
  - Andrea Leo (MoMiLab Research Unit, IMT School for Advanced Studies Lucca, Lucca,Italy)
  - Alina Obermeier (Laboratory for Biomechanics and Biomaterials (LBB), Department of Orthopaedic Surgery, Hannover Medical School, Hannover, Germany)
  - Emiliano Ricciardi (MoMiLab Research Unit, IMT School for Advanced Studies Lucca, Lucca,Italy)
  - Anne Schwarz (Division of Vascular Neurology and Neurorehabilitation, Department of Neu-rology, University of Zurich and University Hospital Zurich, Zurich, Switzerland)
  - Gaetano Valenza (University of Pisa)
  - Antonio Bicchi (University of Pisa and Istituto Italiano di Tecnologia)
  - Matteo Bianchi (University of Pisa)
- **Companion GigaScience article authors (`doi:10.1093/gigascience/giab043`):** Giuseppe Averta, Federica Barontini, Vincenzo Catrambone, Sabine Haddad, Gionata Salvietti, and Matteo Bianchi (with consortium co-authors).
- **University of Pisa (UP) Group A EEG/ECG/EMG subset:** Acquired at the University of Pisa (UP) / Centro di Ricerca E. Piaggio under Ethics Approval No. `1072-2016`.

## Ethics
From Averta et al. (2021) (`PMC8212873`): "All participants gave written informed consent before the start of the experiment. Experiments performed at UP were approved by the Ethics Committee of the Area Vasta Nord-Ovest Toscana, Italy" (Table 1: Approval No. `1072-2016`).

## Derivatives
- `derivatives/neuralreport/`: Sanitized single-file NeuralReport QC report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`) confirming 39/39 recordings (34.222 h at 500 Hz).
