[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001312-blue)](https://doi.org/10.82901/nemar.nm001312)

# U-Limb: University of Pisa raw EEG, ECG, and neck EMG subset

## Overview

Raw BIDS BrainVision conversion (`DatasetType = "raw"`) of the **University of Pisa (`UP`, Group `A`) EEG, ECG, and neck EMG subset** from the multi-center Harvard Dataverse **`U-Limb`** release (`https://doi.org/10.7910/DVN/FU3QZ9`, Version `4.0`, `CC0-1.0`; companion Data Note: Averta et al., 2021, *GigaScience*, `https://doi.org/10.1093/gigascience/giab043`).

## University of Pisa Subset Scope (Converted vs. Omitted)

- **Participants**: 39 healthy adult participants (`sub-UPS02`, `sub-UPS04`–`sub-UPS37`, `sub-UPS39`–`sub-UPS42`), matching all 39 EGI `.mff` recordings deposited under `UP/Data_EEG - ECG/MFF_files/` in `U-Limb` v4.0 (`UPS01`, `UPS03`, and `UPS38` have no `.mff` files in the upstream release).
- **Recordings**: 39 continuous BrainVision recordings (`task-upperlimb`, `34.2220 hours` total at `500 Hz`).
- **Channels (`174`–`176` per recording)**: 128-channel EGI HydroCel Geodesic Sensor Net scalp `EEG` (`E1`–`E128`), plus Polygraph Input Box (PIB) bilateral neck `EMG` (`EMG`), `ECG` (`ECG`), and unused PIB/trigger lines typed as `MISC` following upstream `read_mff_files.m`.
- **Events**: EGI `.mff` hardware and experimental protocol event markers (`BSL_`, `Open`, `Clos`, `Move`, `Blin`, `EMG_`, `Cal_`, `BAD_ACQ_SKIP`, and `DIN*`/`DI*`/`D*` digital trigger codes) documented in `events.json` and `*_events.tsv`.
- **Omitted upstream material**: Kinematic motion-capture recordings (`.mat`/`.csv`), clinical/impairment tables, and data collected at the other five participating centers (`MHH`, `UZH`, `TUM`, `IMT`, and `ETHZ`, including all post-stroke cohorts Groups `α`, `β`, and `γ`) remain in the upstream Harvard Dataverse `U-Limb` v4.0 release and are not included in this University of Pisa electrophysiological subset.

## Upstream Source Citation

- Source title: U-Limb
- **Full Harvard Dataverse citation (`Version 4.0`, `CC0-1.0`)**: Averta, G., Barontini, F., Catrambone, V., Haddadin, S., Handjaras, G., Held, J. P. O., Hu, T., Jakubowitz, E., Kanzler, C., Kühn, J., Lambercy, O., Leo, A., Obermeier, A., Ricciardi, E., Schwarz, A., Valenza, G., Bicchi, A., & Bianchi, M. (2021). *U-Limb*, Version 4.0 [Dataset]. Harvard Dataverse. https://doi.org/10.7910/DVN/FU3QZ9 (`CC0-1.0`)
- **Companion Publication**: Averta, G., Barontini, F., Catrambone, V., Haddad, S., Salvietti, G., & Bianchi, M. (2021). U-Limb: A multi-modal, multi-center database on arm motion control in healthy and post-stroke conditions. *GigaScience*, 10(6), giab043. https://doi.org/10.1093/gigascience/giab043

## Credits and Contributor Roles

- **Source dataset creators (`18` creators of Harvard Dataverse `10.7910/DVN/FU3QZ9` v4.0, listed verbatim in release order in `dataset_description.json` `Authors`)**:
  1. Giuseppe Averta (University of Pisa and Istituto Italiano di Tecnologia)
  2. Federica Barontini (University of Pisa and Istituto Italiano di Tecnologia)
  3. Vincenzo Catrambone (University of Pisa)
  4. Sami Haddadin (Technical University of Munich (TUM), Munich, Germany)
  5. Giacomo Handjaras (MoMiLab Research Unit, IMT School for Advanced Studies Lucca, Lucca, Italy)
  6. Jeremia P. O. Held (University of Zurich and University Hospital Zurich, Zurich, Switzerland)
  7. Tingli Hu (Technical University of Munich (TUM), Munich, Germany)
  8. Eike Jakubowitz (Laboratory for Biomechanics and Biomaterials (LBB), Hannover Medical School, Hannover, Germany)
  9. Christoph Kanzler (Rehabilitation Engineering Laboratory, ETH Zurich, Switzerland)
  10. Johannes Kühn (Technical University of Munich (TUM), Munich, Germany)
  11. Olivier Lambercy (Rehabilitation Engineering Laboratory, ETH Zurich, Switzerland)
  12. Andrea Leo (MoMiLab Research Unit, IMT School for Advanced Studies Lucca, Lucca, Italy)
  13. Alina Obermeier (Laboratory for Biomechanics and Biomaterials (LBB), Hannover Medical School, Hannover, Germany)
  14. Emiliano Ricciardi (MoMiLab Research Unit, IMT School for Advanced Studies Lucca, Lucca, Italy)
  15. Anne Schwarz (University of Zurich and University Hospital Zurich, Zurich, Switzerland)
  16. Gaetano Valenza (University of Pisa)
  17. Antonio Bicchi (University of Pisa and Istituto Italiano di Tecnologia)
  18. Matteo Bianchi (University of Pisa)
- **Companion *GigaScience* Data Note authors (`10.1093/gigascience/giab043`)**: Giuseppe Averta, Federica Barontini, Vincenzo Catrambone, Sabine Haddad, Gionata Salvietti, and Matteo Bianchi (writing on behalf of and with the U-Limb consortium dataset creators above; note that Sabine Haddad and Gionata Salvietti are co-authors of the *GigaScience* article rather than listed creators on the Harvard Dataverse v4.0 dataset record).
- **University of Pisa (`UP`, Group `A`, `SoftPro`) EEG/ECG/EMG subset contributors**: Acquired and curated at the Centro di Ricerca "Enrico Piaggio" and Department of Information Engineering, University of Pisa (Giuseppe Averta, Federica Barontini, Vincenzo Catrambone, Gaetano Valenza, Antonio Bicchi, and Matteo Bianchi) under Area Vasta Nord-Ovest Toscana Ethics Approval No. `1072-2016`.

## Ethics

From Averta et al. (2021) (*GigaScience*, `10.1093/gigascience/giab043`, `PMC8212873`):
> "All participants gave written informed consent before the start of the experiment. Experiments performed at UP were approved by the Ethics Committee of the Area Vasta Nord-Ovest Toscana, Italy" (Table 1, rows `H2`–`H4`: Ethics Approval No. `1072-2016`).

## Derivatives

- `derivatives/neuralreport/`: Sanitized single-file NeuralReport QC report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`) confirming 39/39 recordings (`34.2220 h` at `500 Hz`).
