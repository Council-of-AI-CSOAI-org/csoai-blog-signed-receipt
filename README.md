# Day Signed Receipt Beat Audit

By Nicholas Templeman, CSOAI Ltd (UK Companies House 16939677)

URL: https://councilof.ai

# The Day a Signed Receipt Beat a Compliance Audit

A European bank wanted to deploy a fraud-detection AI. The auditor required:

- An ISO 42001 statement of applicability (90 days)
- A SOC 2 Type II report (6 months)
- A vendor risk questionnaire (3 weeks)

That's **8 months of paperwork** before one model goes live. The bank passed on the AI.

CSOAI's GSPC would have done it differently. On day one, we'd publish:

1. A signed measurement card for **transparency** (the model is documented)
2. A signed measurement card for **safety** (the model refuses jailbreaks)
3. A signed measurement card for **fairness** (the model's false-positive rate is balanced across demographics)
4. A signed measurement card for **accountability** (a log of every prediction lives at sha256 `…`)

Each card is Ed25519-signed. Each signature is verifiable offline. Each one says: *on this date, this AI had these properties.*

That's not certification. That's a **receipt**. Receipts don't expire. Receipts don't require a 90-day re-audit. Receipts are cheap to issue and cheap to verify.

The bank could deploy on day 7 — and re-measure on day 30, day 60, day 90 — and each new measurement is its own receipt.

The auditor can still ask for whatever they want. But the bank's lawyers have something better: **signed, dated, public proof** that the AI was measured, not just claimed.

That's the gap GSPC fills.

---

**Nicholas Templeman**, CSOAI Ltd (UK 16939677).

---

## About CSOAI

CSOAI (Council of AI, operated by CSOAI Ltd, UK company 16939677) is an independent AI-behaviour measurement and evidence organisation.
Live board: https://councilof.ai/board/ (`GET https://councilof.ai/api/gspc` — 34 axes measured; verification is free at https://councilof.ai/gspc-verify/).

---

## See also

- [gspc-board](https://github.com/CSOAI-ORG/gspc-board) — dated GSPC board snapshots
- [councilof-ai](https://github.com/CSOAI-ORG/councilof-ai) — main CSOAI repo
- [councilof.ai](https://councilof.ai) — live measurement board
