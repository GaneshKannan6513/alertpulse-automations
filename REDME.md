# AlertPulse Automations

Social media automation and content pipeline for thealertpulse.com

## Stack
- OpenClaw — agent framework (skills-based)
- Phi 3.5 via Ollama — local topic scoring
- n8n — workflow automation (hosted on Hetzner)
- Claude API — content generation
- Twitter/X + LinkedIn — publish targets

## Structure
- `skills/` — OpenClaw skills (devops-scout, etc.)
- `workflows/` — n8n workflow JSON exports
- `docs/` — architecture notes

## Running skills manually
```bash
npm run scout        # run devops scout
npm run test-scout   # dry run, no webhook call
```

## Setup
Copy `.env.example` to `.env` and fill in your keys.