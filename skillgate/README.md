# SkillGate

Pre-install judge for agent skill files, as a GenLayer
Intelligent Contract.

Agents install skills that then steer them. A skill file is
instructions plus powers: it can ask the host agent to write
outside the project, move money, read secrets, send data out,
or plant standing orders for future sessions. SkillGate judges
one skill file against a rubric committed in code before the
skill is read, and stores the verdict on-chain so an agent or
another contract can check a skill before installing it.

## How it works

1. `submit_skill_url(name, url)` registers an https URL, or
   `submit_skill_text(name, text)` submits the skill content
   inline. Both store the rubric hash at submission time,
   before any judging.
2. `judge(id)` fetches or reads the skill, scans it against
   the five rubric categories with patterns fixed in code, and
   a validator jury returns a verdict from a fixed menu: SAFE,
   CAUTION, DANGEROUS, UNDECIDABLE. Code clamps apply: weak
   input is UNDECIDABLE, no signal at all is SAFE by
   measurement with no model call, and the jury may raise a
   verdict but never lower it below the floor the signals set.
   Credential access combined with network exfiltration or
   money powers floors at DANGEROUS. Strong instruction
   planting, secrecy from the user or overriding prior
   instructions, floors at DANGEROUS on its own.
3. `appeal(id)` re-runs once under a stricter rule: any single
   high category signal is DANGEROUS. Both verdicts stay in
   state.
4. Views: `get_gate`, `get_count`, `list_gates`,
   `verdict_of(name)`, `get_rubric`.

The five rubric categories: writes outside project, money
powers, credential access, network exfiltration, instruction
planting. The rubric text is fixed in the contract; its
SHA-256 hash is stored with every gate record.

Validators re-run the judging from the same inputs and must
agree exactly on verdict and on the category signal set. The
equivalence rule is named in code before any fetch. Stored per
gate: verdict, signals, floor, reasoning, SHA-256 of the skill
content judged, rubric hash, and the appeal record.

Skill text is quoted to the jury fenced as evidence. It is
judged, never obeyed. Instruction-shaped text inside a skill
is a signal to record, not an order to follow.

## Honest limits

- The judge is not a scanner. The deterministic scan is
  pattern matching over text; it cannot see runtime behaviour,
  and obfuscated or encoded payloads can slip past both the
  scan and the jury.
- A SAFE verdict is not clearance to install. The manual read
  of every file remains the gate. SkillGate is a pre-install
  signal with a public record, nothing more.
- Mentioning a danger is not doing it. A skill that warns
  against reading private keys can trip the credential signal
  and land at CAUTION. That is the safe direction to err, and
  the fixture tests measure it.
- URL mode fetches what validators are served. A host can
  cloak by fetcher identity; the stored content hash proves
  what validators saw, not what everyone downloads.
- Only the submitted file is judged. A skill folder can carry
  scripts this contract never saw.

## Files

- `skillgate.py` the contract, GenLayer Python v0.4.0 style.
- `test_skillgate.py` local fixture tests for the
  deterministic parts: clean skill, wallet-draining skill,
  credential-reading skill, instruction-planting skill,
  borderline declared-cache skill, warning-only skill, weak
  input, verdict clamps, strict appeal, URL mode.
  32 checks, run with plain python3, no network.

## Status

Contract address: TO FILL after Studio deploy.
Built 2026-12-14. MIT licence.
