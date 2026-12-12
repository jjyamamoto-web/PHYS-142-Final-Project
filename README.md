# PHYS-142-Final-Project
Drell-Yan Event Generator with VEGAS
## Part A.1: Standard accept–reject sampling

Download and unzip [`partA.1.zip`](partA.1.zip). Open a terminal in the extracted `final 3` folder and run:

```bash
python3 -m pip install numpy
python3 part_a.py --events 10000 --seed 142 --out part_a_output
```

The script saves the accepted events in `part_a_output/events.csv` and the run statistics in `part_a_output/summary.json`. See `PART_A_README.md` inside the ZIP for test and plotting instructions.

## Part A.2: Monte Carlo integration and numerical quadrature

Open [`MonteCarloa).ipynb`](MonteCarloa%29.ipynb) in Jupyter and run the cells from top to bottom.
Open [[`MonteCarloa) (1).ipynb`] in Jupyter and run the cells from top to bottom.

## Part B: VEGAS

Open [`FinalProject(B).jpynb`] in Jupyter and run the cells from top to bottom.

## Part C: Analysis

Import ['Monte-Carlo-AFB_Scattering.ipynb'] into [MonteCarloa).ipynb] or paste the cells at the bottom, and it'll run top to bottom.
