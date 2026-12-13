# Equivalence Ledger

A GenLayer Intelligent Contract that resolves factual claims against
web evidence under an equivalence rule named before judging starts.

Rules, chosen at submission:
- exact: a named field (number, date, name) must match as a typed value
- comparative: meaning must match, wording may differ; refused for
  numeric claims
- undecidable: weak evidence returns UNDECIDABLE, never a forced verdict

Evidence is stripped of non-visible text (script, style, comments,
hidden elements) before any model reads it. Verdict, reasoning, rule,
and a SHA-256 hash of the stripped evidence are stored on-chain.
One appeal per claim re-runs judgment under a stricter rule with a
fresh fetch; both verdicts stay in state.

## Repro

1. Deploy `equivalence_ledger.py` on GenLayer Studio Next (chain 61999).
   No constructor arguments.
2. `submit_claim(statement, evidence_url, rule)` with an https URL.
3. `resolve(claim_id)`, then read `get_claim(claim_id)`.
4. `appeal(claim_id)` once; both verdicts remain readable.

## Limits

Stripping hidden text reduces injection; it does not end it. Visible
text can still mislead a model, and pages can serve different content
to different fetchers. Validators agree on the verdict, not reasoning
wording. Testnet study contract, not a source of truth for real
disputes.

## Licence

MIT

## Deployed

GenLayer Studio (chain 61999): `0x50C9d29c92dD058916c0e05fCBF12E8Db6373C05`
Deploy tx: `0xee9f6606f069688406c82dadf1c568404bd6deb90fc1995d925433015af2ea10`
