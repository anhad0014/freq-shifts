# freq-shifts

## Red Giant Frequency Shift Analysis

This repository contains the analysis workflow used to measure and study frequency shifts in red giant stars.

## Overview

The project is organized around a four-step pipeline:

1. **Light-curve download** for the target sample.
2. **Shift measurements** using cross-correlation methods.
3. **Bulk processing** of the full stellar sample.
4. **Catalogue-level analysis** against additional stellar parameters.

## Main Computation Code

The core computation routines are implemented in **`ccfshifts.py`**.

## Notebooks

- **`download_lcs.ipynb`** downloads KEPSEISMIC light curves used in the analysis.
- **`measurements_parallelised.ipynb`** contains code that uses `ccfshifts.py` to measure shifts for all ~16,000 stars.
- **`catalogues.ipynb`** combines the measured shifts with data from other catalogues to analyze trends with additional parameters.
- Other Jupyter notebooks in this repository are used to generate figures presented in the paper.

## Data Products

The combined catalogues described in `catalogues.ipynb` are available on Zenodo at [https://doi.org/10.5281/zenodo.23763535](https://doi.org/10.5281/zenodo.23763535) and are associated with Bagga et al. (2027).

A companion paper publication will describe the methodology, present key analyses, and discuss their astrophysical implications.

## Status

- Core analysis and shift-measurement workflows are implemented and used for the manuscript results (Bagga et al. 2027 -- submitting soon).
- **Notebook (code) development** is <span style="background-color: #b2f285">complete</span> for figure production and analysis.
- Companion paper publication is in progress.
- Catalogue products have been generated and released on Zenodo [https://doi.org/10.5281/zenodo.23763535](https://doi.org/10.5281/zenodo.23763535).

## Zenodo Usage

[![Zenodo views](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fzenodo.org%2Fapi%2Frecords%2F23763535&query=%24.stats.views&label=views&color=blue)](https://doi.org/10.5281/zenodo.23763535)
[![Zenodo downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fzenodo.org%2Fapi%2Frecords%2F23763535&query=%24.stats.downloads&label=downloads&color=blue)](https://doi.org/10.5281/zenodo.23763535)
