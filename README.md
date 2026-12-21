<div align="center">

<img src="frontend/src/assets/logo.svg" alt="MEMORA logo" width="76" />

# MEMORA

### Keep the days that make a life.

A private, multimodal journal that turns **words, voice, photos and people** into memories you can revisit — with AI summaries, semantic search and local illustrations.

<br />

<a href="https://funny-mooncake-2bf29d.netlify.app/">
  <img src="https://img.shields.io/badge/OPEN%20LIVE%20DEMO-6D4AFF?style=for-the-badge&labelColor=2E1A47" alt="Open the MEMORA live demo" />
</a>

<sub>[funny-mooncake-2bf29d.netlify.app](https://funny-mooncake-2bf29d.netlify.app/)</sub>

<br /><br />

![React](https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?style=flat-square&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/DRF-3.18-A30000?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

![Groq](https://img.shields.io/badge/Groq-Whisper%20%2B%20GPT--OSS-F55036?style=flat-square)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![ComfyUI](https://img.shields.io/badge/ComfyUI-Stable%20Diffusion%201.5-6B4FBB?style=flat-square)
![face_recognition](https://img.shields.io/badge/face__recognition-dlib-2F6F4E?style=flat-square)
![Netlify](https://img.shields.io/badge/Netlify-Deployed-00C7B7?style=flat-square&logo=netlify&logoColor=white)

</div>

[Overview](#overview) · [Key Features](#key-features) · [Screenshots](#screenshots) · [Tech Stack](#tech-stack) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Project Structure](#project-structure) · [Contributors](#contributors)

---

## Overview

**MEMORA** solves a simple problem: your days are split across notes apps, camera rolls and voice recordings, and none of them remember each other. MEMORA puts them in one private space, built for a single reader — you.

It is a working full-stack application, not a mockup. You can write journal entries, record or upload voice memos, keep photos and AI illustrations, and group the people who appear in them. The backend then adds an intelligence layer: transcripts and sentiment from speech, recaps and moods from your writing, semantic search across memories, face suggestions for photos, and illustrations generated on your own machine.

Every account sees only its own data. Every AI result is labelled as AI, and the app never substitutes fake output when a service is not configured.

---

## Key Features

| AI capability | What it does | Powered by |
| --- | --- | --- |
| **Voice intelligence** | Transcribes a memo, detects the spoken language, reads sentiment and writes a short summary | Groq Whisper + GPT-OSS 20B |
| **AI reflections** | Turns one of your journal entries into a summary, mood, themes and an illustration prompt | Google Gemini |
| **AI journal search** | Analyses a natural-language query into themes and sentiments, then expands synonyms | Groq + local fallback |
| **Local image generation** | Creates illustrations from a prompt, a journal entry or a saved reflection | ComfyUI + Stable Diffusion 1.5 |
| **Face grouping** | Detects and encodes faces in your photos and suggests who each face belongs to | `face_recognition` + dlib |
| **Read aloud** | Speaks voice transcripts, reflections and memory-book pages in the browser | Web Speech API |

### 📝 Journal

- Write, edit and delete personal entries, with optional sentiment and recap fields.
- Search by title, date range and sentiment, or run an **AI Analysis** search that breaks a free-form query into themes, keywords and sentiments. It uses Groq when available and falls back to a local synonym map.
- Entry bodies stay private: the media generator only ever receives a title and recap, never the full text.

### 🎙 Voice memos

- Record in the browser or upload MP3, WAV, WebM, MP4 or OGG (up to 25 MB).
- A background worker runs the AI pipeline: **Whisper** transcription, then an LLM that detects the spoken language, the sentiment with a confidence score, and a summary of at most 40 words. The UI polls and shows live status.
- Correct the transcript or summary by hand, replace the recording to re-run the analysis, or send the transcript into the journal with one click.
- Read a memo aloud with pause, resume and stop controls. A built-in accessibility panel offers larger text, high contrast, dark mode, stronger focus outlines, screen-reader announcements and keyboard shortcuts.

### ✨ Reflections and the Memory Book

- Generate a reflection from one of your own journal entries: **summary, mood, themes and an illustration prompt**, with strict model-output validation.
- Create, edit, delete and browse reflections, and search them with **local concept search** that ranks matches in themes, summary text and mood, bridging French and English terms without calling an AI model.
- Open **My Story**, a memory book built from your saved reflections: a cover, page-by-page or two-page reading, keyboard and swipe navigation, and read-aloud with speed control.
- Customise the book with six covers, six page themes and three typography presets. Preferences are saved per user. A saved reflection's illustration prompt can be sent straight to the local image generator.

### 🖼 Media library

- Upload photos (JPEG, PNG, WebP up to 10 MB and 40 megapixels), then organise them into **collections**, mark favourites, browse a gallery or a timeline, and link images to journal entries.
- Generate AI illustrations through **local ComfyUI**: from a typed prompt, a journal entry, or a summary's stored illustration prompt. Prompt precedence, ownership checks and size/step limits are enforced on the server.
- Generated images are re-encoded to clean PNG, so prompt data and EXIF metadata are stripped. Every AI image is clearly labelled in the gallery, result panel and detail dialog.

### 👥 People

- Add the people in your memories, with an optional avatar, and open a personal album for each person.
- Upload photos and MEMORA detects faces locally, stores an encoding and crop for each face, and suggests an existing person when the face distance is close enough.
- Confirm a suggestion, assign a face to another person, or remove it.

### 🔐 Accounts and admin

- Session-based authentication with CSRF protection, email verification (SMTP in production, console output in local development), password reset and an editable profile.
- Accounts lock temporarily after repeated failed sign-ins.
- Three roles — **Administrator**, **Manager** and **Member** — are wired to real Django groups and permissions. Staff can manage users from a dedicated admin page, and Django admin lives at a non-default URL.

<details>
<summary><strong>Engineering highlights</strong> (security, AI reliability, accessibility, testing)</summary>

<br />

- **Owner-scoped by default.** Queries filter on the signed-in user. Foreign IDs return `404` or a generic `400`, and the client can never set `owner`, provenance or status fields.
- **Secrets stay on the server.** Groq and Gemini keys are read only by the Django service layer. No AI key, prompt or provider response is logged, and nothing secret is sent to the browser.
- **Honest AI failures.** Missing keys, quota limits, rate limits, timeouts, rejected audio formats and unavailable models each produce a specific, actionable error. A failed memo is marked failed — never filled with a fake transcript.
- **Safe image generation.** The workflow template is validated before use, the checkpoint is configurable, request fields are allow-listed, and generated files must match the requested dimensions. No partial row or file is stored when generation fails.
- **Accessibility built in.** Semantic landmarks and labels, keyboard-operated dialogs, focus restoration, live regions, reduced-motion support, and user-adjustable text size, contrast, theme and focus styles.
- **Tested and checked in CI.** Django tests and Vitest + Testing Library suites cover the API, AI failure paths, ownership rules and UI behaviour. GitHub Actions runs Django checks and the backend suite on every push and pull request, with a minimum of 60% coverage enforced.

</details>

---

## Screenshots

> Captured from the running application with sample data.

| Landing | Dashboard |
| --- | --- |
| ![MEMORA landing page](docs/screenshots/landing.jpg) | ![MEMORA dashboard](docs/screenshots/dashboard.jpg) |

| Journal | Voice memos |
| --- | --- |
| ![Journal page](docs/screenshots/journal.jpg) | ![Voice memos page](docs/screenshots/voice-memos.jpg) |

| Reflections | Memory Book cover |
| --- | --- |
| ![AI reflections page](docs/screenshots/reflections.jpg) | ![My Story memory book cover](docs/screenshots/memory-book-cover.jpg) |

| Memory Book reading view | Media library |
| --- | --- |
| ![Memory book pages with read-aloud controls](docs/screenshots/memory-book-page.jpg) | ![Media library with collections](docs/screenshots/media-library.jpg) |

| People | |
| --- | --- |
| ![People page](docs/screenshots/people.jpg) | |

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, TypeScript 5.6, Vite 5, React Router 6, CSS design tokens, Web Speech API, MediaRecorder API, Vitest + Testing Library |
| **Backend** | Django 5.2, Django REST Framework 3.18, session auth + CSRF, Pillow, mutagen, `requests`, `google-genai`, `groq` SDK |
| **Database** | SQLite for local development, accessed through the Django ORM |
| **AI / ML** | Groq Whisper (`whisper-large-v3-turbo`), Groq GPT-OSS 20B for language, sentiment and summaries, Google Gemini for reflections, local ComfyUI + Stable Diffusion 1.5 for illustrations, `face_recognition` + dlib for face detection |
| **Deployment & CI** | Netlify for the frontend live demo, GitHub Actions for backend checks, tests and coverage, GitHub for source control |

---

## Architecture

```mermaid
flowchart LR
  subgraph Client["Browser — React SPA"]
    UI["React + TypeScript UI"]
    Native["Web Speech API<br/>MediaRecorder"]
  end

  subgraph Server["Django REST API"]
    API["DRF endpoints<br/>Session auth + CSRF<br/>Owner-scoped queries"]
    Jobs["Background thread<br/>(audio pipeline)"]
  end

  DB[("SQLite")]
  Files[("Local media storage")]
  Groq["Groq API<br/>Whisper + GPT-OSS 20B"]
  Gemini["Google Gemini API"]
  Comfy["Local ComfyUI<br/>Stable Diffusion 1.5"]
  Face["face_recognition / dlib"]

  UI -->|"JSON + multipart /api/*"| API
  Native -.->|"speech + recordings"| UI

  API --> DB
  API --> Files
  API --> Gemini
  API --> Comfy
  API --> Face
  API --> Jobs
  Jobs --> Groq
  API --> Groq
```

- **One origin in development.** The Vite dev server proxies `/api` and `/media` to Django, so session and CSRF cookies work without cross-site configuration.
- **AI runs server-side.** The browser never calls Groq, Gemini or ComfyUI. It only talks to the Django API and uses native browser speech synthesis for read-aloud.
- **Media is stored locally in development.** Uploaded and generated files live under `media/`. In production, files should be delivered through authenticated storage.

---

## Getting Started

### Prerequisites

- **Python 3.11+** (CI uses Python 3.11)
- **Node.js 18+** and npm
- **Git**

Optional, for the AI features:

| Feature | What you need |
| --- | --- |
| Voice memos + AI journal search | A `GROQ_API_KEY` from [console.groq.com](https://console.groq.com/keys) |
| AI reflections | A `GEMINI_API_KEY` and an accessible `GEMINI_MODEL` |
| AI illustrations | Local ComfyUI + a Stable Diffusion checkpoint — see [`docs/COMFYUI.md`](docs/COMFYUI.md) |
| Verification and reset emails | SMTP credentials; without them, emails print in the server terminal |

### 1. Backend

```bash
python -m venv .venv
source .venv/Scripts/activate        # Windows (Git Bash)
# source .venv/bin/activate          # macOS / Linux
# .venv\Scripts\Activate.ps1         # Windows (PowerShell)

pip install --no-deps -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py runserver
```

`--no-deps` is required: `dlib-bin` supplies the `dlib` module from a prebuilt wheel, so pip must not try to build the source-only `dlib` package.

The API is now at `http://127.0.0.1:8000`. Django admin is at `http://127.0.0.1:8000/memory-admin/` by default. Create a staff account with:

```bash
python manage.py createsuperuser
```

### 2. Frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:3000**. The Vite proxy forwards `/api` and `/media` to `http://127.0.0.1:8000`. Set `VITE_API_BASE_URL` in `frontend/.env.local` only when the API runs on a different origin. Never put secrets in `VITE_*` variables.

### 3. Add your AI keys (optional)

Edit the root `.env` file:

```env
GROQ_API_KEY=...
GEMINI_API_KEY=...
GEMINI_MODEL=...
COMFYUI_BASE_URL=http://127.0.0.1:8188
COMFYUI_CHECKPOINT=your-checkpoint-filename.safetensors
```

See [`.env.example`](.env.example) for every supported variable and its default.

### 4. Run the tests

```bash
python manage.py test
```

```bash
cd frontend
npm test
```

---

## Project Structure

```text
MEMORA/
├── apps/
│   ├── accounts/          # users, roles, verification, auth API + pages
│   ├── journal/           # text entries and AI-assisted advanced search
│   ├── audio/             # voice memos and the Groq processing pipeline
│   ├── summaries/         # Gemini reflections, concept search, book preferences
│   ├── media_library/     # uploads, collections, favourites, ComfyUI generation
│   └── people/            # people, photos, face detection and tagging
├── config/                # Django settings and root URL configuration
├── frontend/
│   ├── src/app/           # router and route guards
│   ├── src/features/      # auth, dashboard, journal, audio, summaries, media, people, admin
│   ├── src/components/    # shared, accessible UI primitives
│   ├── src/services/      # API client, CSRF handling and feature API modules
│   └── src/utils/         # speech, announcements, accessibility preferences
├── docs/                  # API contract, ComfyUI guide, screenshots
├── templates/             # server-rendered auth and error pages
├── .github/workflows/     # CI: Django checks, tests and coverage
├── requirements.txt       # pinned Python dependencies
└── manage.py
```

---

## Status and Known Limits

**Implemented:** all six modules above — accounts, journal, voice memos, reflections and memory book, media library, and people — with their React interfaces, Django APIs and tests.

**Not yet included:**

- Production hosting for the Django API and database.
- Owner-scoped media delivery in production. While `DEBUG` is on, Django serves `/media/` files without authentication; stored URLs are unguessable but are not an access-control boundary.
- A task queue such as Celery. Audio processing currently runs on a background thread.
- Server-side throttling and idempotency for the image-generation endpoint.

---

## Contributors

Built by a five-person team.

| Contributor | GitHub |
| --- | --- |
| Alaa Ben Jeddi | [@AlaaBenJeddi29](https://github.com/AlaaBenJeddi29) |
| Nouha Attafi | [@nouha-attafi](https://github.com/nouha-attafi) |
| Achraf Benmouelli | [@AchrafBENMOUELLI](https://github.com/AchrafBENMOUELLI) |
| Mariem Aouadi | [@mariemaouadi25](https://github.com/mariemaouadi25) |
| haideradolfo | [@haideradolfo](https://github.com/haideradolfo) |

---

<div align="center">
<sub>MEMORA — a private, multimodal journal. Built for one reader: you.</sub>
</div>
