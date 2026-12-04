# Chicago Crash Atlas

[Interactive map](https://tomok59.github.io/DSC200_Project/) and cross-filtering dashboard for **577,130 Chicago traffic crashes (January 2021 – April 2026)**, built from the City of Chicago's *Traffic Crashes – Crashes* dataset, plus the pipeline that cleans it.
We obtained the dataset from https://catalog.data.gov/dataset/traffic-crashes-crashes?from_hint=eyJxIjoiIiwic29ydCI6InJlbGV2YW5jZSIsInJlc3VsdHMiOiIxMDAifQ%3D%3D


## Rebuild the data

Requirements: Python 3.9+ with `pandas`, `numpy`, `matplotlib`. About 1.5 GB RAM; takes ~1 minute.

```bash
python3 pipeline/crash_pipeline.py      # or open the notebook and "Run all"
```

The raw file `data/export.csv` is only read, never modified. Running twice gives byte-identical outputs (test AT-02).

## Run the tests

```bash
python3 -m unittest discover -s tests -p "test_*.py" -v   # data, rules, acceptance, size
node --test tests/*.test.mjs                              # filter engine, map rules, performance
```

## View the website locally

The site loads data with `fetch`, so it must be served over HTTP. Opening `index.html` from disk won't work:

```bash
cd docs && python3 -m http.server 8000
# open http://localhost:8000          (add ?perf=1 for the performance overlay)
```

