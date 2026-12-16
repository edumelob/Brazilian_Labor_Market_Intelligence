# Brazilian Labor Market Intelligence

A public-data analytics project designed to investigate employment dynamics in Brazil through official labor-market statistics. It combines administrative employment records and household-survey indicators, documenting their different concepts and limitations. This is a country- and sector-level analysis, **not a company-specific case study**.

## Objectives

- Measure formal job admissions, dismissals, and net job creation.
- Compare employment dynamics across Brazilian states.
- Identify economic sections with stronger or weaker net job creation.
- Track the unemployment rate reported by IBGE's PNAD Contínua.
- Build a repeatable data pipeline, analytical dataset, SQL layer, and dashboard.

## Official data sources

### Novo CAGED — Ministry of Labor and Employment

Novo CAGED provides administrative statistics on formal employment flows, including admissions and dismissals. Official portal: https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/estatisticas-trabalho/novo-caged

This version includes a controlled loader for an official CAGED extract after it has been downloaded. It expects a normalized CSV schema: `competence, uf, section, admissions, dismissals`. Because the Ministry distributes large files and source layouts can vary, the original extract should be retained and the column mapping documented. The repository does not pretend to include or automatically fetch CAGED records.

### IBGE — PNAD Contínua via SIDRA API

- IBGE: https://www.ibge.gov.br/
- SIDRA: https://sidra.ibge.gov.br/
- API: https://apisidra.ibge.gov.br/

The configured query uses SIDRA table 4092 and variable 4099 for the PNAD Contínua unemployment rate. The ingestion command supports Brazil-level and state-level geographic requests. Verify the selected table's available geography and period coverage in SIDRA before extending or publishing the extraction.

### RAIS — Ministry of Labor and Employment

RAIS provides annual structural information on formal employment, including employment stock and remuneration. It is documented as a planned extension in this version; no RAIS records are fabricated or bundled. Official portal: https://www.gov.br/trabalho-e-emprego/pt-br/assuntos/estatisticas-trabalho/rais

## Analytical questions

1. Which states have the largest net job creation?
2. Which economic sections contribute most to net job creation?
3. How do admissions and dismissals evolve over time?
4. Which months show net employment losses?
5. How has the IBGE unemployment rate evolved?
6. How do administrative employment flows differ from household-survey labor indicators?

## Statistical distinction

Novo CAGED measures formal employment flows based on administrative records. PNAD Contínua estimates labor-market conditions using a household survey and covers a broader labor-market concept. Their populations, reference periods, and methods differ; they must not be treated as interchangeable. RAIS is an annual administrative stock dataset, while CAGED focuses on flows.

## Architecture

1. **Source ingestion:** SIDRA API download and controlled import of official CAGED extracts.
2. **Standardization:** normalize dates, numeric fields, state codes, and economic sections.
3. **Transformation:** aggregate CAGED flows by month, state, and economic section.
4. **Quality checks:** required-column checks, date validation, null checks, and automated tests.
5. **Analytics:** admissions, dismissals, net jobs, state ranking, sector ranking, and monthly trends.
6. **SQL layer:** reusable regional, sectoral, and temporal queries.
7. **Presentation:** Streamlit dashboard with Plotly charts.

## Repository structure

```text
brazilian-labor-market-intelligence/
├── app.py
├── pyproject.toml
├── requirements.txt
├── data/raw/{ibge,caged,rais}/
├── data/processed/
├── sql/analysis_queries.sql
├── src/labor_market_intelligence/
│   ├── analytics.py
│   ├── cli.py
│   ├── config.py
│   ├── sources.py
│   └── transform.py
└── tests/test_transform.py
```

## Technology stack

Python, Pandas, NumPy, Requests, SQL, Streamlit, Plotly, and Pytest.

## Setup

Python 3.10 or newer is recommended.

```bash
python -m venv .venv
pip install -r requirements.txt
pip install -e .
```

## Run IBGE ingestion

```bash
labor-market download-ibge --start 2012 --end 2026 --geography 1
```

Use `--geography 3` to request state-level geography where supported by the selected SIDRA table. The CSV is saved to `data/raw/ibge/pnad_unemployment_rate.csv`.

## Prepare and process Novo CAGED

1. Download the official Novo CAGED extract from the Ministry portal.
2. Preserve the original file in `data/raw/caged/`.
3. Map its source fields into the normalized schema below. The example values are illustrative only, not official observations.

```csv
competence,uf,section,admissions,dismissals
2024-01-01,SP,C,100,70
```

4. Process the normalized file:

```bash
labor-market process-caged --input data/raw/caged/caged_normalized.csv
```

The processed output is `data/processed/caged_monthly_by_state_sector.csv`.

## Run dashboard and tests

```bash
streamlit run app.py
pytest -q
```

Tests use deterministic local fixtures and do not require internet access or official source files. The dashboard displays datasets that have actually been prepared; it does not generate substitute data.

## Reproducibility and governance

- Keep raw source files separate from processed outputs.
- Record download dates, source URLs, original filenames, and field mappings.
- Generated datasets are excluded from version control by default.
- Check source definitions, release dates, and revisions before publication.
- Do not infer causality from descriptive trends.

## Roadmap

- Add a fully mapped RAIS ingestion pipeline and annual remuneration analysis.
- Add IBGE labor-force participation and real earnings indicators.
- Add PostgreSQL persistence and dimensional modeling.
- Add source freshness checks, regional maps, and inflation-adjusted wage comparisons.

## Disclaimer

Educational analytics project, not an official statistical release or labor-market forecast. Consult original source documentation and methodology before using results for policy, business, or research decisions.
