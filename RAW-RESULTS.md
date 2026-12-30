# Raw simulation outputs

[Download the raw archive](EVSP-NL-raw.zip) for the 96 runs in results.csv. The earlier EVSP-NL.zip contains the matching inputs, solver source, validation tools and compact records. The raw archive adds the per-run files retained by the experiment launchers.

Use index.csv inside the archive to locate a run by its record filename from EVSP-NL.zip. The index gives the output directory, status, history length, recorded pricing calls and number of returned duties. A blank count indicates unavailable data.

| Directory | Runs | Contents |
|---|---:|---|
| pilot | 32 | Full-grid runs under eight resource scenarios |
| focus | 16 | Four 280-trip timetables, three route methods and one arc method |
| extension | 48 | Paired full-grid and stride-10 runs for 300 to 400 trips |
| batch | | Original pilot and focused batch summaries and launcher logs, plus the focused manifest |

Each run has result.json and solution.json. An empty duty list means no schedule was returned. All 92 route runs include history.json with column-generation iterations. The four arc runs stopped at the network construction limit before optimization.

Pilot and focused directories contain execution.log and signature.json. Extension directories contain job.json, console.log, integer.log (Gurobi), measurements.json (including pricing calls), validation_independent.json and done.json. Log coverage reflects what the launchers saved.

No optimization was rerun for this export. Local project paths were made relative and interpreter paths use the placeholder &lt;ENV&gt;. Solver outputs, timestamps within logs and numerical values are unchanged. The extension file hashes in done.json were checked against the originals and updated for the exported files. Execution signatures record the original experiment settings.

To verify the extracted files on macOS, open a terminal in the extracted directory and run `shasum -a 256 -c SHA256SUMS`.
