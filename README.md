# UNNEXA 3.0 — Career Intelligence OS

An ApnoAI AI/ML internship project by G. Ragasri. A connected career workspace with eight intelligence modules and nine AI actions, a local skill comparison, reusable career profile, job tracker, saved reports, PDF/text import, and responsive light/dark UI.

## Run locally (Windows, macOS, Linux)
1. Install Node.js 22, then extract the ZIP and open the UNNEXA_3 folder in VS Code.
2. Copy `.env.example` to `.env` (Windows PowerShell: `Copy-Item .env.example .env`).
3. Create a Gemini API key at https://aistudio.google.com/apikey. Add it to `.env` as `GEMINI_API_KEY=...`. Leave `AI_PROVIDER=gemini`. Select a model that your account actually supports and whose quota/pricing you accept; the default is `gemini-3.8-flash`. See https://ai.google.dev/gemini-api/docs/models and https://ai.google.dev/gemini-api/docs/pricing. Do not enable paid usage merely to complete this assignment.
4. Run `npm test`, then `npm run dev`. Open http://127.0.0.1:3000. No package installation is required for the backend. PDF import loads pinned PDF.js from jsDelivr at runtime; network access is required for that feature. Scans require manual OCR/text extraction.
5. Click Resume Intelligence > Load sample > Analyze my career fit. This makes a real API request if the key and model are configured. Without a key, the local keyword check, comparison, profile, tracker and history still work.

## Deploy on Vercel
- Create a GitHub repository (e.g. `unnexa-career-intelligence`). Upload **the contents of this folder**, including `api/analyze.js`, `package.json`, `vercel.json` and `.gitignore`, not the outer ZIP. Do not upload `.env` or real resumes.
- Import the repository into Vercel; choose **Other** framework, leave build command empty, output directory default/root, Node.js 22 if selectable. Root directory must contain `index.html` and `api/`.
- Under Project Settings > Environment Variables add `AI_PROVIDER=gemini`, `GEMINI_API_KEY` and `GEMINI_MODEL`. Redeploy. Never insert a secret into browser HTML or use a browser-side `process.env` reference.
- Test the actual deployment in incognito. Run the five-resume evaluation and inspect the real JSON/results before submission. Free tiers, model availability, and hosting terms can change; do not assume permanent free unlimited hosting.
- Optional Groq: set `AI_PROVIDER=groq`, `GROQ_API_KEY` and `GROQ_MODEL`. Keep Gemini selected for ApnoAI unless the mentor explicitly permits otherwise. Switching providers is a server configuration choice; no automatic fallback or dual-model ensemble.

## Evaluation and evidence
- `npm test`: 12 automated backend tests including mocked Gemini transport, schema and evidence validation.
- `npm run evaluate`: sends five **synthetic** test cases to a running app. For a deployed app set `UNNEXA_URL` to the deployment origin (PowerShell: `$env:UNNEXA_URL='https://your-app.vercel.app'`). Results are stored locally in `live-results.json`; manually review, do not commit private resumes.
- `docs/EVALUATION.md`: use five real resumes with consent/anonymization, not the synthetic fixtures alone. Record actual outputs, prompt revision, before/after improvements and screenshots. No live AI evaluation has been fabricated.
- `docs/SUBMISSION.md`: mentor checklist, copy-ready submission notes and demo sequence.
- `docs/dashboard-desktop.png` and `docs/dashboard-mobile.png`: actual browser render with empty local data; not live deployment screenshots.
- `docs/browser-tests.json`: 15 checks passed using Chromium with injected mock storage, navigation history and fetch because external/localhost browser navigation was blocked. Native storage persistence across refresh and live integration were not tested.

## Architecture
Browser → POST `/api/analyze` → input validation → module prompt + few-shot examples → Gemini structured JSON → server schema/rubric/evidence validation → frontend reports. Groq is an optional manually selected alternative. Version 3.0.0 is returned in analysis metadata. Scoring is an indicative model-based rubric, not real ATS access or hiring probability. Exact quote checking verifies existence, not semantic truth; manual review remains necessary. Job tracker is user-entered, not a live job feed.

## Privacy and public release limitations
API keys remain server-side; text submitted for AI analysis goes to the chosen provider, which has its own data-use terms. Anonymize resumes before sending. Local reports/profile/job data are not encrypted or synchronized; users can disable report saving, export and delete local data. PDF.js is fetched from a pinned CDN and parses text in-browser; actual CDN loading and PDF extraction were not verified in this environment. Public endpoint has no authenticated user quotas or distributed rate limiting: use a quota-limited key, monitor usage, and add access controls before broad public promotion. There is no verified security audit, ATS benchmark, real-time job feed, or production SLA. Live deployment and provider calls require your own credentials and must be verified before submission.
