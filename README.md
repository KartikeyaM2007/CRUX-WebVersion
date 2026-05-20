# Crux Web
# Process + Clean + Repair + Generate-Data
Local-first FastAPI web app for cleaning, repairing, and generating financial CSV datasets.

![Crux generation chatbot](docs/assets/crux-generation-chatbot.png)

## What It Does

Crux Web runs in the browser and keeps CSV workflows local to the machine or server where it is deployed.

- Upload or drag/drop CSV files.
- Clean duplicates, blanks, dates, text, and numeric/currency fields.
- Repair broken values with local deterministic rules and optional local Ollama/Llama 3 context.
- Generate synthetic financial/fraud datasets with CTGAN.
- View query interpretation, dataset understanding, before/after samples, workflow animations, and PowerShell-style logs.

Author: **Kartikeya Krishna Mishra**

## Folder Structure

```text
web/
  app.py                    FastAPI app and API routes
  templates/index.html      Browser interface
  static/style.css          UI styling
  static/script.js          UI behavior and chatbot flow
  static/assets/            Product visuals
  data/samples/             Intentional faulty sample CSVs
  docs/DEPLOYMENT.md        Personal domain hosting guide
  docs/assets/              README screenshots
  generation_engine.py      CTGAN synthetic generation
  repair_engine.py          Local repair pipeline
  evaluation_engine.py      Fidelity checks
  requirements.txt          Web dependencies
```

`web/` is independent from `../app`. Push this folder as a standalone web repository if you want to host it separately.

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

## Local LLM

For contextual repair, install and run Ollama:

```powershell
ollama pull llama3
ollama run llama3
```

Crux still runs deterministic cleaning and repair rules without external APIs. Ollama is used only when semantic repair is applicable.

## Generation Example

Ask the generation chatbot:

```text
need to generate a data about financial fraud
```

The app interprets the request, builds or uses a source CSV, trains CTGAN, calibrates numerical distributions, preserves rare fraud flags, and exports a synthetic CSV.

## Verification

The desktop repository includes a full verifier, but the web app can be smoke-tested directly:

```powershell
cd web
python -m py_compile app.py generation_engine.py repair_engine.py evaluation_engine.py
```

For full feature verification, use the desktop verifier from the parent workspace:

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
4. Put Nginx/Caddy in front.
5. Point DNS to the server.
6. Add HTTPS.

## GitHub Notes

This folder is ready to push as its own repository. Runtime CSV outputs, build artifacts, virtual environments, and caches are ignored by `.gitignore`.
