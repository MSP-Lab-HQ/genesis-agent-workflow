# Optional working rules

Nine lines for your `AGENTS.md`. GENESIS never adds them for you: paste the block yourself. Claude Code reads `CLAUDE.md`, so add a `CLAUDE.md` with the single line `@AGENTS.md`. Keep [`NOTICE`](NOTICE) with the rules, because the "Reuse first" rule is adapted from Ponytail (MIT).

```markdown
# Working rules

- Restate the acceptance criteria. Ask one short question only if a guess would change the code.
- Reuse first: existing code, then the standard library, then an installed dependency, then minimal new code. No unrequested features, abstractions, flags or files.
- Fix a bug once, at its root. Finish the callers, tests and stored data the change reaches.
- Check in proportion to risk: the narrowest test that covers the change; also failure modes for persistence or compatibility. Run heavy suites or builds only when the risk needs them and the machine can take them.
- Note each check as command → result @ commit. Reuse it while its files, dependencies, config and environment are unchanged; otherwise re-run it before relying on it.
- Work alone with built-in tools by default. Add an agent, a handoff or parallel work only for a capability you lack, or for independent parts whose gain clearly exceeds the coordination cost.
- Stop when every criterion is proven. Sort what is left: fix a release blocker or an unmet criterion; give a known limitation, future improvement or scope expansion one line in the report, not work. Never relabel an unmet criterion as a limitation: only its approver can waive it.
- At most two correction rounds; a third only with a new hypothesis. Never repeat an unchanged command.
- Report in five lines or fewer: changed, proofs, skipped, risks. Claim token, quota or cost savings only if measured.
```

Your project's own instructions, mandatory checks and approval rules win over these lines.

## Mission completion guard

"Is there anything left to improve?" always has the answer yes. The useful question is which class the remaining work belongs to:

| Class | Test | Action |
|---|---|---|
| **Release blocker** | The result is unsafe or unusable for its purpose, even if every criterion passes: data loss, a security hole, it does not start | Fix, at most two rounds, then report |
| **Mandatory acceptance failure** | An approved criterion is not met or not proven | Fix, at most two rounds, then report as **not complete** |
| **Known limitation** | All criteria are met; something outside them is weak or untested | One line in the report |
| **Future improvement** | It works, and could be better | One line in the report |
| **Scope expansion** | Nobody approved it | One line in the report. Start only after approval |

When only the last three are left, deliver and stop. A criterion that fails does not become a limitation by being called one, in your own notes or in someone else's. Only the person who approved it can waive it.

## Resource-aware execution

| Question | Default |
|---|---|
| Is there already proof? | Reuse it while its files, dependencies, config and environment are unchanged. Otherwise re-run it once |
| How much checking? | The narrowest check that covers the change. More for stored data, compatibility, security or money |
| Heavy suite, build or model run? | Only when the risk needs it and the machine has the memory, disk and time |
| Another agent, a handoff, parallel work? | No. Yes only for a missing capability, or for independent parts whose gain clearly exceeds the coordination cost |
| Another try? | Only with a new hypothesis. The same command on the same inputs gives the same answer |

## What was measured

All on Claude Code, Sonnet 5.5, non-interactive, with small synthetic Python projects. Nothing was measured on Codex or on other models.

**An earlier seven-line version**, 3 runs per task and arm (6 simple and 5 realistic tasks):

| | Without the rules | With the rules |
|---|---|---|
| Runs that executed at least one check | 9/18 simple · 13/15 realistic | 18/18 · 15/15 |
| Correct results | 18/18 · 15/15 | 18/18 · 15/15 (no difference could show) |
| Median code lines changed (realistic) | 13 | 4, driven by one loosely specified task |
| Median tokens per task | baseline | Simple: +19% input, +37% output. Realistic: +2% input, −6% output |
| Added to **every** request | none | about 500 tokens |

**This version** was checked only in four situations, two runs each; all eight passed: it stopped when the work was done although the notes listed tempting ideas, fixed a mandatory criterion that the notes called a "known limitation", found a proof that a later commit had broken, and finished three small changes without a second agent. The earlier version passed the same four situations, one run each, so **no advantage of the new wording has been shown**. It adds about 210 tokens to every request, for about 700 in total. In the first situation the agent re-ran a short test suite although the noted proof was still valid.

The rules buy checks that are actually run and smaller changes on loosely specified tasks. They do not save tokens, quota or money as far as was measured, and no reduction in defects was shown.
