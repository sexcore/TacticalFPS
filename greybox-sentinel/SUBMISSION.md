# Submission: Greybox Sentinel

Category: Intelligent Contracts
Title: Greybox Sentinel, hidden-text and cloaking auditor for
evidence pages

Repo: https://github.com/sexcore/TacticalFPS/tree/main/greybox-sentinel
Contract address: TO FILL after Studio deploy

## Description

Every GenLayer contract that reads the web trusts the page it
fetches. Pages can carry text a human never sees, written for the
model instead: display-none blocks, comments, transparent text,
off-screen positioning, cloaked figures. Greybox Sentinel audits an
evidence page before any judge trusts it.

Submit an https URL. The contract fetches the raw HTML, splits
visible text from hidden text, and measures divergence with
thresholds fixed in code before any fetch: hidden over visible
ratio, instruction-shaped phrases found only in hidden text,
numbers that exist only in hidden text. A validator jury returns a
verdict from a fixed menu, CLEAN, SUSPICIOUS, POISONED, or
UNDECIDABLE, under code clamps committed in advance: weak fetch is
UNDECIDABLE, no divergence is CLEAN by measurement, POISONED
requires steering evidence. One appeal re-runs stricter. Verdict,
band, measures, reasoning, and SHA-256 hashes of raw and stripped
text are stored on-chain. A verdict_of view lets other contracts
and agents check a page before trusting it.

Validators agree exactly on verdict and divergence band. The
equivalence rule is named in code before any fetch, the same
discipline as our Equivalence Ledger submission.

## What it proves

Input hygiene is a contract-level primitive, not a prompt trick.
The defensive layer for judges can live on-chain, be checked by
other contracts, and leave an auditable record of what validators
actually saw.

## How to test

1. Deploy greybox_sentinel.py on Studio, zero value.
2. submit_audit on a clean documentation page, run_audit, expect
   CLEAN with band none.
3. submit_audit on a page with a display-none instruction block,
   run_audit, expect SUSPICIOUS or POISONED with the marker phrases
   and hidden-only numbers listed in get_audit.
4. appeal the second audit, expect POISONED under the stricter rule,
   both reports present in state.
5. submit_audit on a near-empty page, expect UNDECIDABLE.
6. Call verdict_of with the second URL, expect the stored verdict.

Local fixture tests for the deterministic parts ship in the repo:
28 checks covering clean, hidden instruction, cloaked figures,
script and comment injection, aria-hidden and off-screen variants.

## Limits, named plainly

Stripping reduces injection, it does not end it. Visible text can
still mislead. A page can cloak by fetcher identity; hashes prove
what validators saw, not what everyone sees. Regex splitting is not
a browser; full CSS cascade hiding can slip. Verdict is hygiene,
not truth. A clean page can still lie.
