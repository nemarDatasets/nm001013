[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001013-blue)](https://doi.org/10.82901/nemar.nm001013)

# Data accompanying "Vibrotactile auricular vagus nerve stimulation alters limbic system connectivity in humans: A pilot study"

## What this dataset is

Stereotactic EEG from seven epilepsy patients recorded during vibrotactile auricular vagus nerve stimulation (taVNS), released with Donovan et al., PLOS ONE 2025. One continuous recording per participant (task label `tavns`), 2000 Hz.

## Source and license

- Source record: https://zenodo.org/records/14563499 (doi:10.5281/zenodo.14563499)
- License on the source record: CC-BY 4.0
- Paper: https://doi.org/10.1371/journal.pone.0310917

## Conversion for NEMAR

The source recordings were written to BrainVision without filtering, re-referencing or resampling.

## Known limitations

- Electrode coordinates are not part of the source release; `electrodes.tsv` is `n/a`.
- The recording reference is not stated in the source files (`iEEGReference` is `n/a`).
- sub-07 has a markedly larger amplitude than the other participants (median channel s.d. about 440 uV against 25-200 uV); this is how the values are stored in the source and was not altered.
- No participant demographics are provided by the source.

## Ethics

> The study was approved by the Washington University Institutional Review Board prior to enrollment.

Source of this statement: Donovan et al. 2025, doi:10.1371/journal.pone.0310917 (Europe PMC PMC12121794), checked verbatim on 2026-11-28.

## How to cite

Cite the Zenodo record (doi:10.5281/zenodo.14563499) and Donovan et al., PLOS ONE 2025, doi:10.1371/journal.pone.0310917.
