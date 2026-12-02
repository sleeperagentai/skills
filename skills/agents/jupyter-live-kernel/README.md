# jupyter-live-kernel

Gives the agent a stateful Python REPL by driving a live Jupyter kernel with the `hamelnb` script. Variables, imports and DataFrames persist between executions, so it suits step-by-step data exploration where a one-shot script would have to start over each time.

## Example prompts

- "Load `~/data/orders_2026.csv` into pandas in a live kernel and explore it with me: shape first, then revenue by month."
- "Open `notebooks/churn.ipynb`, show me which variables are live in its kernel, and preview `df_features`."
- "Add a cell to `analysis.ipynb` that plots the residuals, then restart and run the whole notebook to confirm it works top to bottom."

## Example output

```text
$ uv run "$SCRIPT" servers --compact
[{"url":"http://127.0.0.1:8888/","notebook_dir":"/Users/me/notebooks"}]

$ uv run "$SCRIPT" execute --path scratch.ipynb --compact \
    --code $'import pandas as pd\ndf = pd.read_csv("/Users/me/data/orders_2026.csv", parse_dates=["created_at"])\nprint(df.shape)'
{"status":"ok","stdout":"(48213, 9)\n"}

$ uv run "$SCRIPT" execute --path scratch.ipynb --compact \
    --code $'m = df.groupby(df.created_at.dt.to_period("M")).revenue.sum()\nprint(m.head(3))'
{"status":"ok","stdout":"created_at\n2026-01    182340.50\n2026-02    171902.25\n2026-03    204117.80\n"}

$ uv run "$SCRIPT" variables --path scratch.ipynb list --compact
[{"name":"df","type":"DataFrame","shape":[48213,9]},{"name":"m","type":"Series","shape":[11]}]
```

The second call reuses `df` from the first: nothing is reloaded. The agent then reports the findings in plain text (48,213 orders, 9 columns, March the strongest of the first three months) and carries on from the same kernel state.

*Illustrative sample, not a recorded run.*
