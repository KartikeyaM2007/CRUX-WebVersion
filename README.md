# Crux Web

## Process + Clean + Repair + Generate. Your CSV Has Issues; Crux Has Receipts.

**Crux Web** is a local-first FastAPI web app for cleaning, repairing, and generating financial CSV datasets. It gives users a browser interface with workflow charts, before/after panels, chatbot routing, PowerShell-style logs, and downloadable CSV outputs.

> No API used. Your CSV stays local. The browser gets the interface; your machine keeps the data.

**Author:** Kartikeya Krishna Mishra

![Crux generation chatbot](docs/assets/crux-generation-chatbot.png)

## What Crux Web Does

Crux Web turns messy tabular data into cleaner, repaired, or synthetic datasets while showing what happened at each step. It is built for financial/fraud-style CSV workflows, but the cleaning and repair passes work on general tabular data too.

| Feature | What It Does | Result |
| --- | --- | --- |
| Upload CSV | Reads user-provided files or built-in samples | Active source dataset |
| Data Cleaning | Removes duplicates, trims text, fills blanks, normalizes values | Clean CSV |
| Data Repair | Applies deterministic repair plus local Ollama context where useful | Repaired CSV |
| Data Generation | Trains CTGAN on repaired data and exports synthetic rows | Synthetic CSV |
| Generation Chatbot | Understands prompts like "generate financial fraud data" | Guided generation run |
| Intelligence Panels | Shows user query, model interpretation, dataset stats, and expected output | Transparent reasoning |
| Workflow Charts | Visualizes cleaning, repair, and generation steps | Scannable process map |
| Runtime Terminal | Streams logs, row actions, warnings, and errors | Inspectable execution |

## Interface Preview

![Crux generation chatbot](docs/assets/crux-generation-chatbot.png)

## Main Workflow

```mermaid
flowchart LR
    A["Upload CSV or choose sample"] --> B["Analyze schema and data quality"]
    B --> C{"User intent"}
    C --> D["Clean"]
    C --> E["Repair"]
    C --> F["Generate"]
    D --> G["Before vs After panel"]
    E --> G
    F --> H["Synthetic CSV"]
    G --> I["Download result"]
    H --> I
```

## Feature Workflows

### Data Cleaning

```mermaid
flowchart LR
    A["Raw CSV"] --> B["Trim strings"]
    B --> C["Normalize blanks"]
    C --> D["Parse numeric and date-like values"]
    D --> E["Drop duplicates"]
    E --> F["Clean CSV"]
```

### Data Repair

```mermaid
flowchart LR
    A["Dirty CSV"] --> B["Scan nulls and anomalies"]
    B --> C["Fix negative amount-like fields"]
    C --> D["Repair labels and dates"]
    D --> E["Use local Ollama if semantic context is needed"]
    E --> F["Validated repaired CSV"]
```

### Data Generation

```mermaid
flowchart LR
    A["User query"] --> B["Interpret request"]
    B --> C["Prepare repaired training data"]
    C --> D["Infer discrete columns"]
    D --> E["Train CTGAN"]
    E --> F["Calibrate numeric distributions"]
    F --> G["Preserve rare fraud flags"]
    G --> H["Export synthetic CSV"]
```

## Query Intelligence

Each feature page includes a compact explanation of what the app believes is happening:

| Field | Meaning |
| --- | --- |
| User Query | The original prompt or selected sample/template |
| Problem Interpreted | What Crux thinks needs to be cleaned, repaired, or generated |
| Model Understanding | Column count, row count, missing values, duplicates, and risky numeric fields |
| Expected Output | What should be different after completion |

This is meant to make the app feel inspectable instead of mysterious. If a run fails, the terminal panel shows the error path instead of pretending everything went fine.

## Folder Structure

```text
web/
  app.py                    FastAPI app and API routes
  templates/index.html      Browser interface
  static/style.css          UI styling
  static/script.js          Chatbot, routing, animations, workflow behavior
  static/assets/            Product visuals
  data/samples/             Intentional faulty sample CSVs
  docs/DEPLOYMENT.md        Personal domain hosting guide
  docs/assets/              README screenshots
  generation_engine.py      CTGAN synthetic generation
  repair_engine.py          Local repair pipeline
  evaluation_engine.py      Fidelity checks
  requirements.txt          Web dependencies
```

`web/` is independent from the desktop app repository. You can deploy it on a personal domain without shipping the PySide6 app shell.

## Run Locally

```powershell
cd web
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
uvicorn app:app --host 127.0.0.1 --port 8000
```

Open:

```text
http://127.0.0.1:8000
```

## Local LLM Setup

For contextual repair:

```powershell
ollama pull llama3
ollama run llama3
```

Crux still runs deterministic cleaning and repair rules without external APIs. Ollama is used only when semantic repair is applicable.

## Example Prompt

```text
need to generate a data about financial fraud
```

Expected behavior:

1. The chatbot routes the user to Data Generation.
2. Crux checks whether a CSV is active.
3. If no CSV is uploaded, it uses a built-in financial sample.
4. It interprets fraud-related intent.
5. It prepares repaired training data.
6. It trains CTGAN locally.
7. It exports a synthetic CSV.

## Data Quality Snapshot

```mermaid
xychart-beta
    title "Example Quality Improvement"
    x-axis ["Missing", "Duplicates", "Negative Amounts"]
    y-axis "Issue Count" 0 --> 100
    bar [70, 18, 64]
    bar [0, 0, 0]
```

The chart above is illustrative of the expected repair direction: issues should fall after cleaning/repair. Actual values are shown in the app's before/after panel for each run.

## Verification

Smoke-test the web code:

```powershell
cd web
python -m py_compile app.py generation_engine.py repair_engine.py evaluation_engine.py
```

Full feature verification can be run from the parent workspace with the desktop verifier:

```powershell
python app\verify_features.py C:\Users\USER\Downloads\dirty_financial_transactions.csv
```

## Deploy To A Personal Domain

See:

[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)

Short version:

1. Put `web/` on a VPS or Python app host.
2. Install `requirements.txt`.
3. Run with `uvicorn app:app --host 127.0.0.1 --port 8000`.
4. Put Nginx or Caddy in front.
5. Point DNS to the server.
6. Add HTTPS.

## Privacy

Crux Web is local-first. Core cleaning, repair, generation, and evaluation do not require external APIs. When LLM-assisted repair is used, it talks to the user's local Ollama runtime.
