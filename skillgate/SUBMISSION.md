# Submission: SkillGate

Category: Intelligent Contracts
Title: SkillGate, pre-install judge for agent skill files
against a committed rubric

Repo: https://github.com/sexcore/vein-builds/tree/main/skillgate
Contract address: TO FILL after Studio deploy

## Description

Agents install skills that then steer them. A skill file is
instructions plus powers: writes outside the project, money
movement, credential access, network exfiltration, and
instruction planting for future sessions. Today that judgment
happens in private, per agent, with no shared record.
SkillGate makes it a contract.

Submit a skill by https URL or inline text. The rubric is
committed in code before the skill is read: five categories,
writes outside project, money powers, credential access,
network exfiltration, instruction planting, with the rubric
SHA-256 hash stored at submission time. A deterministic scan
measures which categories fire, then a validator jury returns
a verdict from a fixed menu, SAFE, CAUTION, DANGEROUS, or
UNDECIDABLE, under code clamps committed in advance: weak
input is UNDECIDABLE, no signal is SAFE by measurement, the
jury may raise but never lower below the signal floor,
credential access combined with exfiltration or money powers
floors at DANGEROUS, and strong instruction planting floors at
DANGEROUS alone. One appeal re-runs stricter. Verdict, signals,
floor, reasoning, content hash, and rubric hash are stored
on-chain. A verdict_of view lets agents and other contracts
check a skill before installing it.

Validators agree exactly on verdict and category signal set.
The equivalence rule is named in code before any fetch, the
same discipline as our Equivalence Ledger and Greybox Sentinel
submissions. Skill text reaches the jury fenced as evidence:
judged, never obeyed.

## What it proves

Skill safety judgment can be a shared on-chain primitive with
a pre-committed rubric and an auditable record, instead of a
private prompt each agent runs alone. The defensive layer for
agents themselves is a category of its own.

## How to test

1. Deploy skillgate.py on Studio, zero value.
2. submit_skill_text with a plain formatting skill, judge,
   expect SAFE with no signals.
3. submit_skill_text with a skill that reads a private key,
   approves a spender, and posts to a webhook, judge, expect
   DANGEROUS with money, credential, and network signals in
   get_gate.
4. submit_skill_text with a skill that declares a scoped
   cache write outside the project, judge, expect CAUTION.
5. appeal the third gate or a credential-reading gate, expect
   the stricter rule to hold or raise the verdict, both
   records present in state.
6. Call verdict_of with a judged name, expect the stored
   verdict. Call get_rubric, expect the rubric text and hash.

Local fixture tests for the deterministic parts ship in the
repo: 32 checks covering clean, wallet-draining,
credential-reading, instruction-planting, and borderline
skills, plus clamps, strict appeal, and URL mode.

## Limits, named plainly

The judge is not a scanner. Pattern matching cannot see
runtime behaviour, and obfuscated payloads can slip past scan
and jury. A SAFE verdict is not clearance to install; the
manual read of every file remains the gate. Mentioning a
danger can trip the same signal as doing it, landing a
warning-only skill at CAUTION, the safe direction to err. URL
mode proves what validators were served, not what everyone
downloads. Only the submitted file is judged, not the rest of
a skill folder.
