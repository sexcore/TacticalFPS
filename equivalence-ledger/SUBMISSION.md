# Portal submission text, ready to paste

Title:
Equivalence Ledger: a claim court that names its equivalence rule before judging

Category: Intelligent Contract

Description:
Equivalence Ledger resolves factual claims against web evidence under an equivalence rule that is named before judging starts. The submitter picks one rule from a fixed menu: exact field (a named number, date, or name must match as a typed value), comparative (meaning must match, wording may differ), or undecidable allowed (weak evidence returns UNDECIDABLE, never a forced verdict). Comparative is refused for numeric claims.

On resolve, validators fetch the evidence page and strip non-visible text (script, style, comments, hidden elements) before any model reads it, then judge the statement against the stripped text under the pre-named rule. Verdict, reasoning, rule used, and a SHA-256 hash of the stripped evidence are stored on-chain. One appeal per claim re-runs judgment under a stricter rule (comparative escalates to exact) with a fresh fetch, and both verdicts stay in state. Nothing is silently overwritten.

What it proves:
Equivalence is a design choice, not a default. Naming the rule before outputs are seen, refusing comparative judgment for numbers, and allowing an honest UNDECIDABLE verdict make validator agreement mean something specific. The stored reasoning and evidence hash make each verdict auditable after the fact.

How to test:
1. Deploy equivalence_ledger.py on Studio Next (chain 61999). No constructor arguments.
2. submit_claim with a statement, an https evidence URL, and rule "exact". Example: statement "The page states the number 42", evidence URL of a page that visibly states it, rule "exact".
3. resolve(0), then get_claim(0). Expect verdict, reasoning, and evidence hash stored.
4. Submit a claim whose evidence does not settle it, rule "undecidable". Expect UNDECIDABLE, not a guess.
5. Submit a comparative claim containing a digit. Expect refusal.
6. appeal(0), then get_claim(0). Expect both verdicts present, appeal rule stricter or equal.

Limits, named plainly:
Stripping hidden text reduces injection; it does not end it. Visible text can still mislead a model, and a page can serve different content to different fetchers. Model diversity alone does not stop hidden-text injection; stripping plus strict typed comparison is the defense used here. Validators agree on the verdict, not on reasoning wording; stored reasoning is the leader's. The evidence hash covers the leader's stripped fetch. This is a testnet contract for studying judgment design, not a source of truth for real-world disputes.

Links to fill at submission time:
- Public repo: https://github.com/sexcore/TacticalFPS/tree/main/equivalence-ledger
- Deployed contract address: 0x50C9d29c92dD058916c0e05fCBF12E8Db6373C05
- Deploy transaction: 0xee9f6606f069688406c82dadf1c568404bd6deb90fc1995d925433015af2ea10 (GenLayer Studio, chain 61999, status ACCEPTED, execution FINISHED_WITH_RETURN; schema verified live)
