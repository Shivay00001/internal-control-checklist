# Internal Control Checklist

Built by [VisionQuantech](https://visionquantech.com) — AI agents, apps & tools for small businesses.

Checklist of internal controls for a small business — cash handling, invoicing, stock, approvals and records — with a score (ticked / 20) and per-category progress, saved locally. **Estimate only — verify with your CA / contract.**

## Run

```bash
python3 app.py            # http://localhost:8000
PORT=9001 python3 app.py  # custom port
```

Stdlib only. No keys, no sign-in, nothing uploaded.

## Tests

```bash
python3 test_sim.py    # engine tests, no server
python3 test_live.py   # live-server HTTP tests
```

## Rules (verified 11 Nov 2026)

- Items are standard, commonly-used internal-control headings for a small business; they are prompts to review, not a legal or audit standard.
- Score % = ticked items / 20 total items x 100, also shown per category.
- Nothing is uploaded; progress is saved locally on this machine only.