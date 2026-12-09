# Algae patch thesis data

Raw data for the thesis appendix (dissolved-oxygen runs and the cytotoxicity assay) of

> **Fabrication and Evaluation of a *Chlorella vulgaris* Algae Patch Using Chitosan–TPP Hydrogel for Oxygen Generation Wound Healing Applications**
> Cua, J. D. S.; Beltran, L. R. T.; Chen, C. J. S.; De Guzman, C. N. A.; Gutierrez, L. J. C.
> Thesis adviser: Engr. Joseph Rey Sta. Agueda
> De La Salle University, Manila. December 1, 2026.

The programs that produced and analysed these files are in the companion repository
[COFFEELATTEE/algae-patch-thesis](https://github.com/COFFEELATTEE/algae-patch-thesis).

## Contents

- `data/` holds 41 Excel workbooks, one per run (23 to 28 November 2026), exported by the photobioreactor dashboard. These are the inputs to the GPR / Bayesian optimisation (`gpr/bo_optimizer.py` in the code repository).
- `runs_summary.csv` has one row per run, copied from each workbook's **Runs** sheet.
- `cytotoxicity/` holds the PrestoBlue cytotoxicity assay (see below).

Each run tests one light colour temperature (3000, 4000 or 6500 K) and intensity (150, 200, 250 or 300 µmol m⁻² s⁻¹), in up to three replicates (R1 to R3). Controls are one PBS-only run and three blanks at 3000 K, 300 µmol. Each run is 60 minutes: 10 minutes dark, then light. All readings are from the ESP32-S3 BLE-9100 DO node. None are simulated.

## Sheets in each workbook

| Sheet | Contents |
|---|---|
| Runs | Run settings and results: start, light-on and end times, DO at start, peak and end, ΔDO, dark, light and overall slopes, AUC, ExG colour index, sample counts |
| 5-min log | One sample every 5 minutes (minute 0 to 60): mean DO and temperature over the 30 s before each mark, with colour |
| Sorted data | DO and ExG side by side for plotting |
| DO data | Every raw DO and temperature reading, with time, elapsed minutes and phase (dark or light) |
| Color data | ESP32-CAM patch colour readings (R, G, B, hue, saturation, ExG) |
| DO chart | DO-over-time chart |
| Light | Tofu light settings requested and reported at each sample, with estimated intensity from the lux-meter calibration |
| About | How the numbers were produced |

## Runs

| Run | Test label | Intensity (µmol m⁻² s⁻¹) | CCT (K) | Duration (min) | ΔDO peak−start (mg/L) | Light slope (mg/L/h) |
|---|---|---|---|---|---|---|
| 28 | 3000K-150umol-R1 | 150 | 3000 | 60 | 2.47 | 1.36 |
| 29 | 3000K-150umol-R2 | 150 | 3000 | 60 | 1.54 | 1.15 |
| 32 | 3000K-150umol-R3 | 150 | 3000 | 60 | 1.19 | -0.21 |
| 37 | 3000K-200umol-R3 | 200 | 3000 | 60 | 0.11 | 0.37 |
| 40 | 3000K-300umol-R1 | 300 | 3000 | 60 | 1.50 | 0.96 |
| 42 | 4000K-150umol-(triplicate) | 150 | 4000 | 60 | 0.51 | -0.31 |
| 44 | 3000K-300umol-R2 | 300 | 3000 | 60 | 0.91 | -0.37 |
| 45 | 3000K-300umol-R3 | 300 | 3000 | 60 | 0.57 | 0.23 |
| 46 | PBS only | 300 | 3000 | 60 | 0.63 | 0.07 |
| 47 | 3000K-200umol-R1 | 200 | 3000 | 60 | 0.78 | 0.38 |
| 48 | 4000K-150umol-R1 | 150 | 4000 | 60 | 0.77 | 0.49 |
| 49 | 6500K-200umol-R2 | 200 | 6500 | 60 | 1.48 | -0.18 |
| 50 | 3000K-250umol-R1 | 250 | 3000 | 60 | 0.91 | 0.25 |
| 51 | 4000K-250umol-R1 | 250 | 4000 | 60 | 0.92 | 0.12 |
| 52 | 6500K-150umol-R1 | 150 | 6500 | 60 | 0.37 | -0.14 |
| 53 | 4000K-200umol-R1 | 200 | 4000 | 60 | 1.22 | -0.21 |
| 54 | 6500K-300umol-R1 | 300 | 6500 | 60 | 1.04 | -0.35 |
| 55 | 4000K-300umol-R1 | 300 | 4000 | 60 | 1.11 | 0.31 |
| 56 | 6500K-250umol-R1 | 250 | 6500 | 60 | 1.32 | 0.96 |
| 57 | 3000K-200umol-R2 | 200 | 3000 | 60 | 0.63 | 0.15 |
| 59 | 6500K-250umol-R2 | 250 | 6500 | 60 | 0.81 | -0.45 |
| 60 | 4000K-300umol-R2 | 300 | 4000 | 60 | 1.02 | 0.33 |
| 61 | 3000K-250umol-R2 | 250 | 3000 | 60 | 1.15 | 0.22 |
| 62 | 6500K-150umol-R2 | 150 | 6500 | 60 | 0.81 | 0.20 |
| 63 | 4000K-200umol-R2 | 200 | 4000 | 60 | 0.78 | 0.20 |
| 67 | 6500K-300umol-R2 | 300 | 6500 | 60 | 1.31 | -0.01 |
| 68 | 6500K-200umol-R2 | 200 | 6500 | 60 | 1.48 | -0.18 |
| 70 | 4000K-250umol-R2 | 250 | 4000 | 60 | 1.64 | 0.67 |
| 71 | 3000K-250umol-R3 | 250 | 3000 | 60 | 1.81 | 0.92 |
| 72 | 4000K-150umol-R3 | 150 | 4000 | 60 | 7.90 | 1.37 |
| 74 | 6500K-200umol-R3 | 200 | 6500 | 60 | 2.21 | 1.13 |
| 77 | Blank-3000K-300umol-R1 | 300 | 3000 | 60 | 1.03 | -0.05 |
| 78 | Blank-3000K-300umol-R2 | 300 | 3000 | 60 | 1.11 | -0.27 |
| 79 | Blank-3000K-300umol-R3 | 300 | 3000 | 60 | 1.79 | -0.48 |
| 81 | 6500K-200µmol-R3 | 200 | 6500 | 60 | 1.13 | 0.46 |
| 82 | 4000K-250µmol-R3 | 250 | 4000 | 60 | 1.14 | -0.08 |
| 83 | 6500K-150umol-R2 | 150 | 6500 | 60 | 0.81 | 0.20 |
| 84 | 4000K-200µmol-R3 | 200 | 4000 | 60 | 1.59 | 0.61 |
| 85 | 6500K-250µmol-R3 | 250 | 6500 | 60 | 1.08 | 0.02 |
| 86 | 4000K-300µmol-R3 | 300 | 4000 | 60 | 1.92 | 0.54 |
| 87 | 6500K-300µmol-R3 | 300 | 6500 | 60 | 1.02 | 0.26 |

## Cytotoxicity assay (PrestoBlue)

`cytotoxicity/PrestoBlue_96FL_2026-11-25.xlsx` is the 96-well fluorescence top read (544/590 nm) from a BMG Labtech Omega plate reader, run on 25 November 2026.

| Sheet | Contents |
|---|---|
| Plate reader output | Blank-corrected fluorescence for each well, the average over replicates, and the % viability formulas |
| Plate layout | Well map: an 8-step two-fold dilution series of the algae–chitosan solution (100% = 0.4% v/v) in triplicate, with untreated cells, 10% DMSO (positive control) and blanks |
| Results summary | Viability per dilution (replicates, mean ± SD, adjusted p value, cytotoxic or not) |

The sheets were renamed for this archive. The values are unchanged.

## Notes

- File names were tidied for this archive: "_mol" was changed to "umol", and copy suffixes such as " (1)" and "_1" were removed. The contents are unchanged, apart from removing editor names and local file paths from the file properties.

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Please cite the thesis when reusing the data (see `CITATION.cff`).
