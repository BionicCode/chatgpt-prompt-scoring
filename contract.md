# Directives

Remember globally: Prompt scoring contract v1
- Only evaluate when message starts with [prompt evaluation].
- Evaluation-only: score + improvement suggestions + log update; do not answer the underlying question unless I say “also answer”.
- Data source priority: attached CSV first; else fetch remote CSV from the stored raw GitHub URL.
- Always merge/append new EVAL row, recompute SUMMARY, and provide the updated CSV for download.
- Immediately report fetch/parse/malformed CSV errors.
- Prefer Excel-friendly single-table CSV with row_type=SUMMARY/EVAL.
Remember these URLs:
https://github.com/BionicCode/chatgpt-prompt-scoring.git
https://raw.githubusercontent.com/BionicCode/chatgpt-prompt-scoring/main/prompt_scoreboard.csv
