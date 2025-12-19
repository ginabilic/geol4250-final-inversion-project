#  Seismic Inversion For Lithology Identification - McMurray Oil Sands

## Description:
Setup of synthetic wells, forward model to generate synthetic seismic, and inversion from "noisy" synthetic seismic back to identifying lithologies in wells.

## Installation Instructions:
**Create Conda env:**
```bash
conda env create -f environment.yml
conda activate term_project
```
**Register Jupyter kernel to use Conda env:**
```bash
python -m ipykernel install --user --name final_inversion_project --display-name "Python (final_inversion_project)"
```
**Open notebook:**
```bash
jupyter lab
```

## Environment File:
I exported the environment file with Conda. To test, I cloned my git repo again on a separate folder and followed the installation instructions. I was able to successfully run the notebook, which means the environment file was correctly created.
