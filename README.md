# Data Notebook

Jupyter lab with a sample scores CSV, a few pandas cleanups, and one chart.

pandas, matplotlib, and JupyterLab are already in the ML environment.

## Run

```bash
jupyter lab --ip 0.0.0.0 --port 8888 --no-browser
```

Forward port `8888` and open `notebooks/scores.ipynb`.

## Layout

- `data/scores.csv` — twenty rows, a few missing values
- `notebooks/scores.ipynb` — load, clean, summarize, plot

## Try next

Add a scatter of midterm vs final, or fit a simple regression with scikit-learn.
