# ResumeIQ

ResumeIQ compares a resume against a job description and tells you how well they match, what's missing, and what to fix.

All scoring runs locally, with no paid APIs. An LLM can optionally be switched on to improve the wording of rewrite suggestions, but it never touches the scores.

## What it does

- Reads resumes from PDF, DOCX or TXT (up to 5 MB), or from pasted text
- Splits the resume into sections (summary, skills, education, experience, projects) and pulls out contact details
- Reads the job description and separates required skills from preferred ones
- Scores the match and shows the evidence behind each part of the score
- Runs ATS-readiness checks (section headers, visible skills, length, formatting risks)
- Suggests what to add or rewrite, and exports the report as Markdown

## How the score works

The overall score combines five parts:

| Part | What it measures |
|---|---|
| Skills | Required and preferred job skills found in the resume, using a skill taxonomy with aliases (e.g. PostgreSQL counts toward SQL) |
| Keywords | Overlap between meaningful resume terms and job terms |
| Similarity | Cosine similarity between the cleaned resume and job text |
| Experience | Whether projects/experience mention the job's keywords, use action verbs and include numbers |
| ATS | Section headers, visible skills, email present, length and formatting |

Suggestions are rule-based: missing required skills are flagged first, bullets without numbers get a nudge to add impact, and ATS warnings are listed with fixes.

## Optional LLM rewrites

Off by default (`USE_LLM=false`). When enabled, ResumeIQ sends only the rewrite context (not the raw file) to an OpenAI-compatible `/chat/completions` endpoint and asks for an improved summary and bullet examples as JSON. If the key, network or response fails, it falls back to the local suggestions.

```bash
cp .env.example .env
# then set:
USE_LLM=true
NVIDIA_API_KEY=your_key_here
NVIDIA_BASE_URL=https://integrate.api.nvidia.com/v1
NVIDIA_MODEL=nvidia/llama-3.1-nemotron-nano-8b-v1
```

`make llm-status` (or `GET /llm-status`) shows whether it's configured. The key is never returned.

## Tech stack

- **Backend:** Python, FastAPI, pypdf, python-docx
- **Frontend:** React (Vite)
- **Tests:** pytest

## Running it

```bash
make setup      # creates .venv, installs Python and frontend dependencies
make backend    # API on http://127.0.0.1:8000 (docs at /docs)
make frontend   # app on http://127.0.0.1:5173
```

Other commands:

```bash
make test       # backend tests
make sample     # analyse the sample resume in samples/
make calibrate  # run the scoring calibration cases
make verify     # tests + calibration + frontend build
```

## Project structure

```text
backend/app/
  core/analyzer.py       matching and scoring
  core/parser.py         PDF / DOCX / TXT text extraction
  core/schemas.py        data models
  data/skills.py         skill taxonomy and aliases
  services/llm_service.py  optional rewrite enhancement
  main.py                FastAPI app
backend/tests/           pytest suite
frontend/src/            React app
samples/                 sample resume, job description and calibration cases
```

## Privacy

Uploaded files are written to a temporary file only while being parsed. Nothing is stored: there are no accounts, no database and no resume history.

## Limitations

- Scanned (image-only) PDFs won't extract useful text
- The ATS score is a heuristic, not a guarantee of how a real ATS will behave
- Skill detection is limited to what's in the taxonomy
