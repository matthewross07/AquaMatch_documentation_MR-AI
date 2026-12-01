# AquaMatch_documentation (MR-AI Fork)

Experimental MR-AI fork (`matthewross07/AquaMatch_documentation_MR-AI`) of [AquaSat/AquaMatch_documentation](https://github.com/AquaSat/AquaMatch_documentation), extending the AquaMatch `{bookdown}` documentation with the phycocyanin chapter (source file `bookdown_raw/09_phyco_harmonization.Rmd`) and adding a `local_mode` configuration profile.

Primary upstream repository contact: Matthew Brousil (matthew.brousil AT colostate.edu)

This repository is covered by the MIT use license. We request that all downstream uses of this work be available to the public when possible.

## Purpose

This repository hosts the GitHub Pages website containing the [{bookdown}](https://bookdown.org/) documentation for the [AquaMatch WQP harmonization](https://github.com/AquaSat/AquaMatch_harmonize_WQP) process.

Site: aquasat.github.io/AquaMatch_documentation

## Reproducing the phycocyanin run

To rebuild the site locally after running the phycocyanin harmonization pipeline:

1. Place `drive_mirror/` and the sibling repositories (`AquaMatch_download_WQP_MR-AI/` and `AquaMatch_harmonize_WQP_MR-AI/`) in the same parent folder. The raw WQP snapshot and local exports in `drive_mirror/` are not tracked in git.
   - Archive location for `drive_mirror/`: [OWNER TO ADD ARCHIVE LINK/DOI]
2. Run `targets::tar_make()` from this repository root. In `local_mode`, phycocyanin inputs are read from `in/phyco/` and `../drive_mirror/`, while the other parameter groups use deauthenticated Google Drive fetches (or locally cached files in `in/`).

## Differences from upstream that must not be merged as-is

- `_targets.R` defaults `R_CONFIG_ACTIVE` to `"local_mode"` when unset, and reads `phyco_drive_ids.csv` from the sibling download and harmonize repositories.
- `src/change_ext.R` strips absolute repo root paths before returning file targets, sets `self_contained = FALSE` in `bookdown::gitbook()` (preventing Pandoc 3 from base64-embedding every PNG into `docs/*.html`), and copies `in/*/*.png` and `chapters/*_files/` into `docs/`.
- `config.yml` includes the `local_mode` profile.
