# Gnani AI Voice Claims Workspace

A redesigned dark dashboard for the Roadside Voice Motor Claim Intake application. The UI has been rebuilt as a responsive claims workspace while retaining the existing FastAPI backend, Gnani AI integrations, voice capture flow, claim engine, policy verification, injury pause logic, and API routes.

## Features

- Responsive dark dashboard with claim overview, case details, voice assistant, and synthetic demo records.
- Gnani Prisma v3.0 streaming STT with REST fallback.
- Evon v3.5 multilingual claim extraction and follow-up.
- Timbre v3.0 text-to-speech with replay and mute controls.
- Push-to-talk by mouse/touch or Spacebar.
- Claim read-back, voice correction, policy/vehicle verification, and injury-first emergency handling.

## Project structure

```text
gnani-voice-claim-dashboard/
├── app/
│   ├── __init__.py
│   ├── claim_engine.py
│   ├── config.py
│   ├── gnani_client.py
│   ├── main.py
│   ├── normalizer.py
│   └── policy_store.py
├── data/
│   └── synthetic_policies.json
├── static/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── tests/
│   ├── test_claim_engine.py
│   └── test_normalizer.py
├── .env.example
├── .gitignore
├── pyproject.toml
└── requirements.txt
```

## Setup (Windows / Git Bash)

1. Install Python 3.10+.
2. Open Git Bash in this project directory.
3. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/Scripts/activate
   ```

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Create your local environment file:

   ```bash
   cp .env.example .env
   ```

6. Open `.env` and set your real `GNANI_API_KEY`. Keep this file private and never commit it.

7. Start the server:

   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8000
   ```

8. Open `http://localhost:8000`.

> Microphone access works on `localhost` or on an HTTPS origin. For phone testing over a LAN, use a secure HTTPS tunnel or deploy behind HTTPS.

## Run tests

```bash
pytest -v
```

## Notes

- The policy and vehicle records in `data/synthetic_policies.json` are synthetic demo data.
- The API key is read server-side from `.env`; it is not included in the project package.
- The redesign changes the frontend presentation and small UI-state bindings only. The claim engine and Gnani client implementation are preserved from the uploaded project.
