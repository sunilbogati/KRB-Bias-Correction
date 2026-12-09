# Physiography-informed bias correction of IMERG rainfall in complex Himalayan terrain

**Spatial percentile accuracy and daily-scale applicability**

Sunil Bogati, Bhogendra Mishra, Kabita Kunwar, Bhoj Raj Ghimire, and Bibhuti Pokharel. Manuscript RSASE-D-26-02951, *Remote Sensing Applications: Society and Environment* (submitted manuscript; DOI not provided).

## Scope

This repository documents the original working publication workflow for 36 DHM stations in Nepal's Karnali River Basin during JJAS 2001–2020. It implements constrained spatial Ridge regression for four wet-day percentiles, nested station holdout, six daily-product comparisons, forward and combined station–year holdouts, August 2014 retrospective evaluation, raster inference and verification diagnostics.

The public notebook is a documented refactoring of the supplied executed publication notebook. Analytical code has been preserved; setup, formatting and documentation have been revised for local execution. No integrated AWPCR method or new scientific experiment has been introduced.

## Getting started

Run the following commands from the repository root (Python virtual environment recommended):

```bash
python -m venv .venv
```

Activate with `source .venv/bin/activate` on macOS/Linux, or `.venv\Scripts\activate` in Windows Command Prompt. Then:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `KRB_Physiography_informed_bias_correction.ipynb`, copy authorized inputs into `./data/input/` using the directory tree and schema in section 1 of the notebook, verify source conventions, and execute all cells sequentially. The default configuration writes timestamped outputs to `./data/outputs/RSASE_<UTC timestamp>/`. The original reported environment is listed in `environment-reference.txt`; the dependency list is not a verified lockfile. Exact numerical reproduction should be checked against the original environment and source data.

## Data availability

DHM gauge observations are restricted and not distributed in this package. Obtain authorization from the data provider. The satellite and ancillary inputs must be acquired separately under their applicable terms. Refer to the notebook for the input schema, temporal aggregation and CRS conventions. No input data, station-level outputs or saved notebook outputs are bundled.

## Interpretation and limitations

- Historical calendar-day IMERG overlaps the gauge day by approximately 21 hours; it is not exact historical gauge-day alignment.
- Verify completeness of the pre-aggregated August 2014 file and the source NDVI reference years before reporting results.
- Fitted raster agreement is not independent spatial validation; the 2014 and 2016–2020 holdouts were examined during revision.
- Daily error, historical percentile accuracy, rainfall occurrence and extreme detection are separate objectives.
- Before publishing outputs, verify all source-data redistribution permissions and remove private paths or restricted data. The `.gitignore` is a safeguard, not a substitute for manual review.

## Verification of this refactoring

All 21 analysis cells have identical executable Python ASTs to the supplied working notebook. All code cells compile and the notebook validates under nbformat. Synthetic checks were performed on continuous metrics, nested Ridge, the anchor map, and bounded isotonic projection. The full data-dependent workflow was not rerun in the refactoring environment; rerun with authorized inputs and compare outputs before tagging a publication release.

## Citation and license

Cite the manuscript above; update this citation after publication. A code license has not been selected. The authors/institutions should choose and add the appropriate license before public release.
