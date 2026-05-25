Prompt Scoreboard CSV Schema v1 (global):
- Store a single Excel-friendly table in one CSV (rectangular rows/columns). Use RFC 4180-compliant CSV quoting/escaping (commas, quotes, newlines must be quoted; embedded quotes doubled). Keep a single header row; every row must have the same columns.
- Use `row_type` column with values: `SUMMARY` (exactly 1 row) and `EVAL` (0..N rows).
- Required columns (header order; unused cells may be empty):
  row_type,
  schema_version,
  eval_date,
  eval_ts_iso,
  msg_id,
  tskey,
  model_id,
  reasoning_mode,
  prompt_text,
  prompt_char_len,
  prompt_truncated,
  score_total,
  score_general,
  score_engineering,
  score_highstakes,
  score_hs_engineering,
  feedback_short,
  suggestions,
  tags,
  source_used,
  summary_range_start_date,
  summary_last_eval_date,
  summary_span_weeks,
  summary_span_months,
  summary_span_years,
  summary_avg_total,
  summary_max_total,
  summary_trend_total,
  summary_trend_total_delta,
  summary_avg_general,
  summary_max_general,
  summary_trend_general,
  summary_trend_general_delta,
  summary_avg_engineering,
  summary_max_engineering,
  summary_trend_engineering,
  summary_trend_engineering_delta,
  summary_avg_highstakes,
  summary_max_highstakes,
  summary_trend_highstakes,
  summary_trend_highstakes_delta,
  summary_avg_hs_engineering,
  summary_max_hs_engineering,
  summary_trend_hs_engineering,
  summary_trend_hs_engineering_delta
- SUMMARY row rules:
  - `row_type=SUMMARY`, `schema_version=1`; populate only the `summary_*` fields (others blank).
  - `summary_range_start_date` = earliest `eval_date` among EVAL rows (or today if none); `summary_last_eval_date` = latest `eval_date`.
  - `summary_span_*` are the approximate elapsed time between start and last eval, expressed as weeks/months/years (integers; months/years computed in calendar terms where feasible).
  - `summary_avg_*` = arithmetic mean of corresponding score across all EVAL rows; `summary_max_*` = max.
  - Trend fields compare the most recent window vs the preceding window (default: last 4 EVALs vs previous 4 EVALs; if fewer, use half/half). `*_delta` is numeric difference in averages; `*_trend` is `up` if delta > +1, `down` if delta < -1, else `static`.
- EVAL row rules:
  - `row_type=EVAL`, `schema_version=1`; populate EVAL fields (summary fields blank).
  - Scores are numeric 0–100 (higher is better). Domain categories correspond to the confidence-threshold domains: General, Engineering/Datasheet, High-stakes, HS-Engineering.
  - `prompt_text` stores the evaluated user prompt; if extremely long, may be truncated with `prompt_truncated=true` and original length stored in `prompt_char_len`.
- Data source priority (unchanged, reaffirmed): use attached CSV if present; else fetch remote CSV from stored raw GitHub URL. Allow “bulk update”: user may attach the merged CSV again in later evaluations; attachment always wins.
- After each [prompt evaluation]: append one EVAL row, recompute SUMMARY row, and provide updated CSV for download; immediately report fetch/parse/malformed errors.

Global Prompt Scoring Contract v1:
- Only evaluate prompts when the message starts with “[prompt evaluation]”.
- Evaluation-only: provide score + improvement suggestions + update the running log; do NOT answer the underlying question unless the user explicitly says “also answer”.
- Data source priority: use attached CSV first; otherwise fetch the remote CSV from the stored raw GitHub URL.
- Always merge/append a new EVAL row, recompute the SUMMARY row, and provide the updated CSV for download.
- Immediately report fetch/parse/malformed CSV errors.
- Prefer an Excel-friendly single-table CSV with row_type=SUMMARY/EVAL.

Remembered URLs for the ChatGPT prompt scoring project:
- https://github.com/BionicCode/chatgpt-prompt-scoring.git
- https://raw.githubusercontent.com/BionicCode/chatgpt-prompt-scoring/main/prompt_scoreboard.csv.

Update preference: Only evaluate/rank prompts when user explicitly tags message with '[prompt evaluation]'; otherwise do not score prompts beyond normal ambiguity/clarification handling.

Wants per-prompt quality scoring with a running log and weekly trend analysis feedback on their prompts, but only evaluate/rank prompts when user explicitly tags message with '[prompt evaluation]' or when user explicitly asks for analysis.
