# Greybox Sentinel

Hidden-text and cloaking auditor for evidence pages, as a GenLayer
Intelligent Contract.

Validators read web pages and judge. Pages can carry text a human
never sees: display-none blocks, comments, script payloads,
transparent or zero-size text, off-screen positioning, cloaked
variants served to fetchers. Measured adversarial work found hidden
page text becoming the consensus answer on most tested pages, while
stripping plus strict typed comparison held. Every contract that
reads evidence needs the evidence checked first. This one checks.

## How it works

1. `submit_audit(url)` registers an https URL, returns an audit id.
2. `run_audit(id)` fetches the raw HTML inside the nondet block,
   splits visible text from hidden text, and measures divergence:
   hidden over visible ratio with thresholds fixed in code,
   instruction-shaped phrases found only in hidden text, numbers
   that exist only in hidden text. A jury then returns a verdict
   from a fixed menu: CLEAN, SUSPICIOUS, POISONED, UNDECIDABLE.
   Code clamps apply: weak fetch is UNDECIDABLE, no divergence is
   CLEAN by measurement, POISONED requires steering evidence.
3. `appeal(id)` re-runs once with a stricter rule: any
   instruction-shaped hidden phrase is POISONED. Both reports stay
   in state.
4. Views: `get_audit`, `get_count`, `list_audits`, `verdict_of(url)`
   so other contracts and agents can check a page before trusting it.

Validators re-run the audit from the same inputs and must agree
exactly on verdict and divergence band. The equivalence rule is
named in code before any fetch. Stored per audit: verdict, band,
ratio, markers, hidden-only numbers, reasoning, SHA-256 of the raw
HTML, SHA-256 of the stripped visible text.

## Honest limits

- Stripping reduces injection; it does not end it. Visible text can
  still be written to mislead a model.
- A page can cloak by fetcher identity. The stored hashes prove
  what validators saw, not what everyone sees.
- Regex splitting is not a browser. Text hidden only through a
  full CSS cascade can slip past.
- Script and style bodies are scanned for instruction markers but
  excluded from the divergence ratio.
- Verdict is hygiene, not truth. A clean page can still lie.

## Files

- `greybox_sentinel.py` the contract, GenLayer Python v0.4.0 style.
- `test_greybox_sentinel.py` local fixture tests for the
  deterministic parts: clean page, hidden instruction, cloaked
  figures, script and comment injection, aria-hidden and
  off-screen variants, band thresholds, verdict clamps.
  28 checks, run with plain python3, no network.

## Status

Contract address: TO FILL after Studio deploy.
Built 2026-12-13. MIT licence.
