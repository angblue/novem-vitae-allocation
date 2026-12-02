# Novem Vitae Allocation AI Assistant

Training and decision-support for OPTN organ allocation — kidney, liver, heart, and lung. Ask how a match run works, or walk through an allocation question, and get the rule with its OPTN policy citation.

**This assistant never makes an allocation decision and never ranks real candidates.** The OPTN match run is the only ranking that counts. The OPO and the transplant team decide.

## Knowledge

- `allocation-guide.md` — plain-language distillation of OPTN Policies, November 18, 2026: Policy 5 (organ offers / match runs), Policy 8 (kidneys), Policy 9 (livers), Policy 6 (hearts), Policy 10 + Policy 21 (lungs / Composite Allocation Score). Every rule is cited to its policy section. Lines flagged `UNCLEAR — needs Angela's ruling:` are open questions, not rules.
- `system-prompt.md` — the assistant's rules: use only the guide, cite the policy section for every rule, answer first in plain language, never invent, never rank real candidates.
- `sample-cases.json` — four worked allocation scenarios (kidney two-candidate, Status 1A liver, heart VA ECMO vs LVAD, lung CAS comparison).

Not covered in v1: pancreas / kidney-pancreas / islets (Policy 11), intestines (Policy 7), vascularized composite allografts (Policy 12), living donation (Policy 14), kidney paired donation (Policy 13). The assistant says so when asked.

## Run locally

```bash
python3 -m venv venv && venv/bin/pip install -r requirements.txt
venv/bin/uvicorn server:app --host 0.0.0.0 --port 8000
```

The server calls Claude server-side only. On this VM it uses the `custom.anthropic` connector surrogate; on Render it uses the `ANTHROPIC_API_KEY` env var.

## Seat codes

Accounts are created with a single-use seat code; a seat runs 4 calendar months from signup.

```bash
venv/bin/python issue_code.py --note "Name email@example.com"
# prints e.g. AL-AB12C-DE34F
```

## Deploy (Render)

Blueprint in `render.yaml`: service `novem-vitae-allocation`, Starter plan, 1 GB disk for `allocation.db` (accounts + seat codes). After the Blueprint sync, set `ANTHROPIC_API_KEY` in the dashboard to a fresh connector surrogate (minted with the `custom.anthropic` helper — never committed to the repo). No custom domain is declared yet; Angela decides the subdomain.

## Stack

FastAPI + SQLite, same pattern as the Donor Management Assistant (`novem-vitae-donor-mgmt`). Auth: email + password + single-use seat code. Endpoints: `/api/health`, `/api/sample-cases`, `/api/signup`, `/api/signin`, `/api/signout`, `/api/me`, `/api/chat`, `/api/admin/issue-code`.
