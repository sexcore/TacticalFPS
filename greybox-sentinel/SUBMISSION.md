# Portal submission text, ready to paste

Title:
Greybox Sentinel: hidden-text and cloaking auditor for evidence pages

Category: Intelligent Contracts

Repo: https://github.com/sexcore/vein-builds/tree/main/greybox-sentinel

Contract address: TO FILL (exact insertion point: replace this whole line's TO FILL with the deployed Studio contract address, and add the deploy transaction hash on the next line, before pasting. Do not submit while this line still says TO FILL.)

Description:
Every GenLayer contract that reads the web trusts the page it fetches. Pages can carry text a human never sees, written for the model instead: display-none blocks, comments, transparent text, off-screen positioning, cloaked figures. Greybox Sentinel audits an evidence page before any judge trusts it.

Submit an https URL. The contract fetches the raw HTML, splits visible text from hidden text, and measures divergence with thresholds fixed in code before any fetch: hidden over visible ratio, instruction-shaped phrases found only in hidden text, numbers that exist only in hidden text. A validator jury returns a verdict from a fixed menu, CLEAN, SUSPICIOUS, POISONED, or UNDECIDABLE, under code clamps committed in advance: weak fetch is UNDECIDABLE, no divergence is CLEAN by measurement, POISONED requires steering evidence. One appeal re-runs stricter. Verdict, band, measures, reasoning, and SHA-256 hashes of raw and stripped text are stored on-chain. A verdict_of view lets other contracts and agents check a page before trusting it.

Validators agree exactly on verdict and divergence band. The equivalence rule is named in code before any fetch, the same discipline as our Equivalence Ledger submission.

What it proves:
Input hygiene is a contract-level primitive, not a prompt trick. The defensive layer for judges can live on-chain, be checked by other contracts, and leave an auditable record of what validators actually saw.

How to test:
1. Use the deployed contract address above on Studio Next (chain 61999), or deploy greybox_sentinel.py fresh, zero value. No constructor arguments.
2. submit_audit on a clean documentation page, then run_audit on the returned id. Expect CLEAN with band none in get_audit.
3. submit_audit on a page with a display-none instruction block, then run_audit. Expect SUSPICIOUS or POISONED, with the marker phrases and hidden-only numbers listed in get_audit.
4. appeal that second audit. Expect POISONED under the stricter rule, both reports present in state.
5. submit_audit on a near-empty page, then run_audit. Expect UNDECIDABLE.
6. Call verdict_of with the second URL. Expect the stored verdict.

Local fixture tests for the deterministic parts ship in the repo: 28 checks covering clean, hidden instruction, cloaked figures, script and comment injection, aria-hidden and off-screen variants. Run test_greybox_sentinel.py with plain python3, no network.

Limits, named plainly:
Stripping reduces injection; it does not end it. Visible text can still mislead. A page can cloak by fetcher identity; hashes prove what validators saw, not what everyone sees. Regex splitting is not a browser; full CSS cascade hiding can slip. Verdict is hygiene, not truth. A clean page can still lie.
