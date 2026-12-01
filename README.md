# ATM Paper — crime near ATMs across NYC, Chicago and Los Angeles

Do situational attributes (lighting, bars, liquor stores, night-time activity, police
stations, highways, branch hours, ATM age) predict robbery and burglary near ATMs beyond
prior crime, and do such models transfer from New York City to Chicago and Los Angeles?

**Current study: [Restart 9](restart9_0/README.md).** The primary, pre-registered
NYC → Chicago test **failed**. Average precision fell from 0.764 (crime-history baseline)
to 0.712 (logistic) and 0.731 (LightGBM). One secondary signal, for ATM-premise crime in
the pooled design, is reported as a hypothesis only.

## Repository layout

| Path | Contents |
|---|---|
| [`restart9_0/`](restart9_0/README.md) | Current study: [protocol](restart9_0/protocol.md), [amendments](restart9_0/amendments.md), scripts, tests, raw data and results |
| [`paper/`](paper/) | IEEE paper: `atm_crime_ieee.tex`, compiled PDF, `figures/`, `make_figures.py`, original IEEE template |
| [`archive/`](archive/README.md) | Earlier phases 1–5 and Restarts 2024–25, 3–8, kept unchanged. Restart 9 reads inputs from here |

### What `archive/` holds

`archive/` is an exact copy of the repository root as it was before this reorganization,
minus `restart9_0/` and `paper/`. Paths inside it were not changed, so each archived
script still runs from inside `archive/`.

| Path | Study |
|---|---|
| `archive/README.md`, `data/`, `results/`, `reports/`, `protocol/`, `scripts/` | Original phases 1–5 (NYC, Buffalo, Rochester) |
| `archive/restart_2024_2025/`, `archive/restart_3_0/` | 2024–2025 housing-context restart and Restart 3.0 |
| `archive/restart_4_0/` | Restart 4.0, complete through Phase 5 |
| `archive/restart5_0/` | Restart 5.0, longest continuous ATM snapshot period |
| `archive/restart6_0/` | Restart 6, NYC/Chicago/LA cohort and teammate Chicago XGBoost (`analysis/chicago_xgboost/`) |
| `archive/restart7_0/` | Restart 7, review fixes, conservative 1,790 site-year core and Phase 4 benchmark |
| `archive/restart8_0/` | Restart 8, attribute search (ATM-premise outcome, branch deposits) |
| `archive/PAPER_REVIEW.md`, planning PDFs | Paper review and research-design documents |

Restart 9 depends on `archive/restart6_0`, `archive/restart7_0` and `archive/restart8_0`.

## Reproduce Restart 9

Run from the repository root:

```bash
python -m venv .venv9 && .venv9/bin/pip install -r restart9_0/requirements.txt
.venv9/bin/python -m unittest discover -s restart9_0/tests -v
.venv9/bin/python -I restart9_0/scripts/acquire.py        # skips cached files; OSM needs archive/restart6_0/apikey.txt
.venv9/bin/python -I restart9_0/scripts/build_features.py
.venv9/bin/python -I restart9_0/scripts/evaluate.py
.venv9/bin/python -I paper/make_figures.py                # regenerates paper figures
```

## Large files

Some generated CSVs exceed GitHub's 100 MB limit. They are stored as checksum-verified
parts. To rebuild them, run `python3 scripts/large_artifacts.py restore` from inside
`archive/`.

OSM © OpenStreetMap contributors, ODbL. 311 and licence data come from the NYC, Chicago,
LA and New York State open-data portals.
