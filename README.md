# Evaluating the Consistency of Multiple LLMs

## Summary
This project is an R Markdown workflow for evaluating the consistency of large language models in classification tasks. It combines R and Python to prepare a stock-news sentiment dataset, submit repeated classification requests to seven LLMs, extract valid labels from responses, and calculate intra-rater and inter-rater reliability metrics. The notebook also outlines a planned multiclass task on AI's impact on jobs and tasks. API keys and generated experiment outputs are not included in the published files.

## Repository layout
- `code/`: contains the published analysis notebook.
  - `code/llm_consistency.Rmd`: main workflow, including study design, sample-size calculations, data extraction, LLM calls, label extraction, and reliability functions.

## How to run
1. Install R 4.4.1 and a compatible Python 3.12 environment.
2. Open `code/llm_consistency.Rmd` in RStudio or another R Markdown-capable environment.
3. Install the R packages used by the notebook, including packages for data handling, reliability analysis, and rendering. The notebook states that its original environment used `renv`.
4. Install the Python packages imported in the notebook, including pandas, python-dotenv, and the LangChain provider integrations.
5. Configure credentials outside the notebook. The workflow expects a stock-news API token for data collection and API keys for OpenAI, Anthropic, Cohere, Groq, and Mistral.
6. Configure the R Markdown Python execution environment, then render or run the notebook. Live data retrieval and model calls require valid credentials, network access, provider availability, and may incur API charges.

## Suggested improvements
- Add the completed input datasets and de-identified output files, where licensing and API terms permit, so reported results can be reproduced without rerunning paid model calls.
- Record the exact prompt text, replicate count, temperature, token limit, and runtime dates with the final results.
- Add a final results section with model-level reliability estimates, confidence intervals, invalid-label counts, and agreement with the gold standard.
- Add an explicit Python `os` import before environment variables are read in the model setup chunk.
- Include package lock files and a documented Python environment specification with the published project files.
