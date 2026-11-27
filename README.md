<div align="center">

# The Verification Loop

**Define → Delegate → Verify → Decide**

Engineers are no longer typists. They are orchestrators and decision makers.

[![The Verification Loop — a strategic map of agentic engineering](docs/preview.png)](docs/preview.png)

</div>

---

A straight line is a handoff. **A loop is an engineering system.**

This repo maps the operating model for engineering with coding agents: how to brief them, how to run them in parallel, how to verify their work, and how to keep the final decision human.

## The operating cycle

| Move | What it means | The question it answers |
| --- | --- | --- |
| **01 · Define** | Requirements, constraints, non-functional bars, and technical choices — including what *not* to build. | *What are we actually building?* |
| **02 · Delegate** | Right-sized tasks with a definition of done, the right tools, and strict guardrails. | *Who does what, and inside which boundaries?* |
| **03 · Verify** | Review the evidence, not every line: tests, browser checks, agent proof, and a second model. | *What proves this works?* |
| **04 · Decide** | Accept, iterate, or rethink. The engineer owns the outcome. | *Does this ship?* |

**Accept** advances to production. **Iterate** loops back to **Delegate**. **Rethink** loops back to **Define**.

## Inside Delegate → Verify

A **Lead Agent** splits the brief across three parallel **Worker Agents**. Their `diff`, `tests`, and `types` join `YOUR CODE` as grounding evidence, feeding a single review surface:

**The Developer Review Report**

- 🟢 **Changes** — verified by code *(deterministic)*
- 🟢 **Tests** — verified by code *(deterministic)*
- 🟡 **Summary** — AI-generated *(needs human scrutiny)*
- 🟡 **Risks** — AI-assessed *(needs human scrutiny)*

Green is grounded. Amber is judgment. The report is what you review; the code is the substrate.

## The testing machinery

- **Pre-production testing** runs inside **Delegate + Verify** — the automated verification engine.
- **Testing in production** starts after **Accept** — Deploy → Release → Post-Release.

## View it

The flow is a single, dependency-free HTML file.

```bash
open index.html
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

```
.
├── index.html        # the interactive, responsive flow
└── docs/
    └── preview.png   # rendered preview
```
