# Simulating Vaccine Opinion Dynamics via a LLM-ABM Framework

This repository provides the cleaned code associated with the paper:

**Simulating Vaccine Opinion Dynamics via a Large Language Model-Driven Agent-based Modeling Framework: A Case Study of Chautauqua County, New York**

## Repository Structure

- `src_latest/src/`: simulation and network-generation code
- `src_latest/validation/`: verification and sensitivity-analysis scripts
- `src_latest/visualization/`: plotting scripts
- `src_latest/data/`: small runtime datasets used by the included examples

## Data Note

Private or restricted source files are not included. In particular, the ground-truth vaccination file `data/input/00_NYS_County_vax_rate_by_age.csv` is intentionally excluded.

## Example Entry Points

```bash
python src_latest/src/run_network_complete.py
python src_latest/src/run_subs.py
python src_latest/validation/verification_alpha.py
```

## Citation

If you use this repository, please cite the associated paper above.
