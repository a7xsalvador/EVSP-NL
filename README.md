# Multi-Depot Electric Bus Scheduling with Nonlinear Full Recharging

Research materials for the study by Gabriel Salvador-Jiménez and Luis Miguel Torres.

## Downloads

| File | Contents |
|---|---|
| [EVSP-NL.zip](EVSP-NL.zip) | Python and Cython solver source, tests, synthetic inputs, compact records and schedules |
| [EVSP-NL-raw.zip](EVSP-NL-raw.zip) | Individual outputs for all 96 runs, 92 column-generation histories and 48 Gurobi logs from the extension |
| [results.csv](results.csv) | One row per run for all three groups |
| [RAW-RESULTS.md](RAW-RESULTS.md) | File descriptions, log coverage and integrity checks |

Extract the two archives into separate directories. To trace a result, open **index.csv** in the raw archive. Its first column names the JSON file in the solver archive's **records/** directory. Its second column points to the corresponding raw output directory. Local paths were anonymized without changing numerical results.

## Check the results without a solver

From the directory containing the extracted contents of **EVSP-NL.zip** run `python verify.py` with Python 3.10 or later. This checks the recorded solver and input SHA-256 hashes, reconstructs all 67 available schedules using the inverse charging curve, checks costs, compares paired LP bounds within 1e-6 and regenerates results.csv. It does not re-solve the LPs or prove integer optimality.

| Group | Runs | Design | Limit per run |
|---|---:|---|---:|
| pilot | 32 | 280 and 400 trips, seeds 123 and 567, scenarios S0–S7 | 120 s |
| focus | 16 | 280 trips, S1, four seeds, arc and three pricing strategies | 13,500 s |
| extension | 48 | 300 to 400 trips in steps of 20, S1, four seeds, strides 1 and 10 | 3,600 s |

The four comparison seeds are 123, 345, 456 and 567. There are 56 distinct input hashes. Some pilot cases recur at a different time limit. The extension includes all paired nonlinear full-grid and stride-10 runs above 280 trips in the follow-up campaign. Keep budgets separate. LOWRES-10 reduced deadhead cost in 22 of 24 extension pairs and tied twice. Seed 123 accounts for 1,552 of the 1,620 units saved.

## Files and interpretation

- instances/ contains synthetic JSON inputs. Identical instances may have different file names across groups.
- records/ contains one JSON per run. Each combines the original solver result and solution, with group added, instance paths shortened and local interpreter paths removed. Empty duties mean no schedule was returned.
- results.csv reports normalized deadhead cost, LP lower bound, relative gap as a fraction of incumbent cost, vehicle count, charging events, peak reserved chargers at one station, and elapsed seconds. Blank entries indicate unavailable values. For arc runs the network size limit was reached before optimization. The zero bound is a placeholder. LP optimality applies to the discrete route relaxation. Integer recovery uses a restricted master.
- evsp/ contains the models, pricing, charging and validation routines. Stride 1 uses the full grid. Larger strides use restricted pricing with full-grid checks.

## Run the software

The archived runs used Python 3.14.8 on macOS arm64, NumPy 2.5.3, SciPy 1.18.1, Cython 3.3.0 and Gurobi 13.0.1. See each record for exact settings. Use an isolated Python environment and a C++17 compiler. The tests use HiGHS through SciPy.

```sh
python -m pip install -r requirements.txt Cython==3.3.0 setuptools
python build_cython.py
python -m unittest discover -s tests
```

To repeat a recorded run, install gurobipy matching your Gurobi environment and provide a suitable Gurobi license. For example, after compiling the extension run

```sh
python replay.py records/focus_n280_seed345_S1_bateria60_cg10.json new-run
```

Wall times and time-limited incumbents can vary across systems. For an alternative solver use `python run.py solve --help` to select HiGHS and Python pricing.

The [earlier thesis implementation](https://github.com/a7xsalvador/EVSP-CR) and [master's thesis](https://bibdigital.epn.edu.ec/handle/15000/26652) document the original framework. This archive covers the nonlinear extension, developed with assistance from ChatGPT. The thesis experiments are separate.
