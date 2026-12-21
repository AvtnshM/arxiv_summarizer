# ArXiv Paper Summarizer

An automated pipeline that collects recent research papers from selected arXiv categories, generates plain-language summaries with Groq's Llama 4 Scout model, and produces a PDF newsletter. A Streamlit dashboard provides a searchable interface for browsing the generated summaries.

**Repository:** https://github.com/AvtnshM/arxiv_summarizer

## What it does

1. **Fetches papers from arXiv.** The fetcher retrieves the 20 latest papers from each of five categories: `cs.LG` (Machine Learning), `cs.CV` (Computer Vision), `cs.AI` (Artificial Intelligence), `cs.CL` (Computation and Language), and `stat.ML` (Statistics – Machine Learning). The target is 100 papers per run.
2. **Generates summaries.** The summarizer sends each paper's title and abstract to Groq's `meta-llama/llama-4-scout-17b-16e-instruct` model. It processes papers in batches, uses concurrent requests, and saves progress to CSV after each batch.
3. **Creates a newsletter PDF.** The newsletter generator formats the processed summaries into `output/newsletter.pdf`, using WeasyPrint where available and ReportLab as a fallback.
4. **Provides a dashboard.** The Streamlit dashboard lets users browse the processed papers, filter by arXiv category, search titles/authors, inspect individual summaries, regenerate a summary, and generate or download the newsletter PDF.

## Automation

GitHub Actions runs the pipeline automatically on **Mondays and Thursdays at 00:30 UTC** (06:00 IST). It can also be started manually:

1. Open the [Actions tab](https://github.com/AvtnshM/arxiv_summarizer/actions).
2. Select **Run ArXiv Summarizer and Update Data**.
3. Select **Run workflow** on the `main` branch.

The workflow installs the required system libraries, installs Python dependencies, runs the fetcher, summarizer, and newsletter generator, then commits the processed CSV back to the repository.

The workflow requires a repository Actions secret named `GROQ_API_KEY`. Add it under **Settings → Secrets and variables → Actions**. Do not put API keys in source code or commit your `.env` file.

## Access the generated data

- [Processed paper summaries (CSV)](data/processed/summarized.csv)
- [Generated HTML newsletter](output/newsletter.html)
- [Workflow runs and logs](https://github.com/AvtnshM/arxiv_summarizer/actions)

The scheduled workflow stores the processed CSV in the repository. The PDF is generated in the Actions runner; the current workflow does not publish it as a downloadable repository file.

## Run the Streamlit dashboard

The dashboard is included in the repository, but **it is not currently deployed as a public website**. To open it on your computer:

1. Clone the repository and enter its folder:
   ```bash
   git clone https://github.com/AvtnshM/arxiv_summarizer.git
   cd arxiv_summarizer
   ```
2. Create and activate a Python virtual environment (optional but recommended), then install dependencies:
   ```bash
   python -m venv .venv
   ```
   On Windows:
   ```cmd
   .venv\Scripts\activate
   ```
   On macOS/Linux:
   ```bash
   source .venv/bin/activate
   ```
   Install packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Create a `.env` file in the repository root and add your Groq key:
   ```text
   GROQ_API_KEY=your_groq_api_key
   ```
   The key is needed for summary regeneration features. Do not commit this file.
4. Start the dashboard:
   ```bash
   streamlit run app/generate_dashboard.py
   ```
5. Open the local URL printed by Streamlit (usually **http://localhost:8501**).

The dashboard reads `data/processed/summarized.csv` and `data/raw/papers.csv` from the repository. The processed CSV is tracked in Git; the raw data directory is excluded from Git.

## Project structure

```text
arxiv_summarizer/
├── .github/workflows/
│   └── run_pipeline.yml       # Scheduled and manual GitHub Actions workflow
├── app/
│   ├── fetch_arxiv.py         # Fetches recent papers from arXiv
│   ├── summarize_papers.py    # Generates summaries with Groq
│   ├── newsletter_generator.py# Builds the PDF newsletter
│   └── generate_dashboard.py  # Streamlit dashboard
├── data/
│   ├── raw/                   # Fetched paper metadata (not tracked)
│   └── processed/
│       └── summarized.csv    # Generated summaries
├── output/                    # Generated newsletter files (not tracked)
├── requirements.txt
└── README.md
```

## Configuration

The arXiv categories, paper count, Groq model, and summarization batch/concurrency settings are defined in the Python scripts under `app/`. The scheduled workflow is configured in `.github/workflows/run_pipeline.yml`.

## Notes

- LLM-generated summaries are intended as a reading aid. Consult the original paper before relying on technical claims.
- Summary generation uses the Groq API and is subject to its model availability, rate limits, and account usage limits.
- The dashboard's regeneration controls call the Groq API and require `GROQ_API_KEY`.
- The GitHub Actions workflow and the Streamlit dashboard are separate: Actions runs the scheduled data pipeline; Streamlit serves the interactive dashboard when launched locally or deployed to a hosting service.

## License

Apache-2.0. See [LICENSE](LICENSE).
