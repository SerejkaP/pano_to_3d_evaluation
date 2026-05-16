# Experiments

## Data Splits

- The data splits used for **2D-3D-Semantics** are located in the `splits/` folder.
- To create your own custom split, use `split_test.py`.

## Data Preparation

Once you have generated your own `test.txt` file for 2D-3D-Semantics, run `export_test.py` to obtain:
- **OB3D** data (contains a precomputed test set ready for experiments)
- **2D-3D-Semantics** data for running experiments

## Results

All metrics from conducted experiments are stored in the `data/` folder.

## Configuration

Data and model configuration files (using **Python Hydra**) are located in the `conf/` folder.

## Running Experiments

To run experiments, execute:

```bash
python evaluate.py
