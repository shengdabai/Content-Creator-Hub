# X Content Creation MVP

Monolith Web App for creating English X posts from URL / text / image input, with style learning, draft generation, scoring, and a draft library.

## 1. Implemented MVP Scope

- Input Hub: URL + text + image upload
- Insight Extractor: core claim, key points, evidence, novelty, audience value, tweetable angles
- Style Studio:
  - import historical post samples (textarea or txt/csv)
  - manual style guide
  - rebuild structured style profile
- Draft Composer:
  - post types: `hot_take`, `insight_post`, `thread`, `contrarian`, `personal_brand`
  - tones: `safe`, `sharp`, `bold`
- Draft Scoring:
  - `style_match`, `clarity`, `attention`, `novelty`, `overall`
- Draft Library:
  - query and browse all generated drafts

The web app can generate and score drafts from text using built-in rules, without a model account or API key. A compatible model is optional.

## 2. Project Structure

```text
X-Content-Creation-MVP/
├─ app/
│  ├─ main.py
│  ├─ db.py
│  ├─ config.py
│  ├─ services/
│  │  ├─ ai_client.py
│  │  ├─ ingest.py
│  │  ├─ style_engine.py
│  │  └─ content_pipeline.py
│  ├─ templates/
│  └─ static/
├─ docs/
│  └─ X内容创作工具-MVP技术方案.md
├─ data/
├─ requirements.txt
└─ .env.example
```

## 3. Setup

### Try local text drafting without an API key

Use Python 3.11 or later. From the repository root, start in a fresh checkout without a local `.env` in `x-content-mvp/`. No key or social account is needed for this trial. Installing dependencies may require internet access.

```bash
cd x-content-mvp
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
OPENAI_API_KEY='' python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000/>. Paste sample text into the text box, leave the URL and image blank, and click **Generate Drafts**. The app saves the ranked drafts in local SQLite and displays them on the source page. Press Ctrl+C to stop the server.

Keep the server on loopback. Supplying a URL can trigger a network fetch. Uploading an image is not required for this text trial.

### Optional model-backed drafting

Supply `OPENAI_API_KEY` through your local environment (or an untracked `.env` in `x-content-mvp/`) only if you want model-backed drafting. Set `OPENAI_BASE_URL` if using a different OpenAI-compatible Chat Completions gateway. Then start the same server without the blank `OPENAI_API_KEY=''` prefix. The chosen gateway can receive your input text and any images used for analysis. Keep credentials out of Git.

This web app drafts posts, not audio or video. The separate YouTube CLI uses Anthropic for scripts and an online `edge-tts` service for narration. Uploading requires separate YouTube authorization and is not part of this trial. See the [repository guide](../README.md) for the CLI boundaries.

## 4. API Endpoints

- `POST /api/sources` create source and run full pipeline (url + text)
- `POST /api/extract/{source_id}` rerun extraction only
- `POST /api/style/import` import style samples and rebuild profile
- `POST /api/drafts/generate/{source_id}` regenerate drafts for a source
- `POST /api/drafts/score/{source_id}` rescore latest drafts
- `GET /api/drafts` list drafts
- `GET /healthz` health check

## 5. Notes

- Uploaded images are stored in `data/uploads/`.
- Data is stored in SQLite at `data/x_content_mvp.db`.
- When the model is not configured or a model response fails, the app falls back to built-in drafting rules.
- The AI client calls an OpenAI-compatible Chat Completions endpoint directly via `requests` (no `openai` package dependency). Point it at any compatible gateway with `OPENAI_BASE_URL`.
- Uploaded files are restricted to image types (`.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`); other extensions are rejected.
