# DORA Incident Scenario Generator

Synthetic incident-narrative generator and rules engine for testing a DORA
(EU Digital Operational Resilience Act) major-incident classification copilot.
Two components, same rules engine, two different environments.

## What's in here

| File | What it is | Where it runs |
|---|---|---|
| `dora_generator.html` | Interactive browser tool: fact-entry form, live classification ledger, narrative generator, coverage dashboard | Open directly in a browser, or view inside a Claude.ai artifact panel |
| `dora_generator_cli.py` | Same rules engine + gap-aware sampling, batch generation from the terminal | Command line, with your own Anthropic API key |
| `requirements.txt` | Python dependency (`anthropic` SDK) | — |

## The rules engine

Both files implement the same classification logic, ported 1:1 between JS and
Python, and unit-tested against each other for consistency:

- **Article 9(1)–(6)** of Commission Delegated Regulation (EU) 2024/1772 — the
  six materiality thresholds (clients/counterparts/transactions, reputational
  impact, duration/downtime, geographic spread, data losses, economic impact)
- **Article 6** — the criticality gate (must affect a critical/important
  function, an authorised/supervised service, or involve malicious access)
- **Article 8** — combination logic: malicious unauthorised access alone is
  sufficient; otherwise 2-of-6 thresholds must be met

If the RTS thresholds are ever amended, update the constants in **both**
`evaluate()` implementations (JS in the HTML file, Python in the CLI) — they
are not shared code, just parallel ports.

## Coverage quotas

Random generation clusters toward whatever's easiest to write (dramatic
cyberattacks, obvious major incidents). Both tools instead target:

- **Sector:** 50–65% credit institutions, remainder spread across payment
  institutions, e-money institutions, insurers, investment firms, and CASPs
  — matching the real 2025 skew reported by the ESAs
- **Root cause:** 8–18% cyber-caused, rest non-cyber — real incidents are
  mostly mundane
- **Threshold distance:** roughly even thirds between clearly-major,
  boundary (exactly 2-of-6, or one criterion barely over), and clearly-not-major
- **Narrative style:** ~55% stated plainly, ~30% vague/hedged, ~15%
  internally inconsistent — stresses extraction, not just classification

Each new scenario checks the running mix against these targets and steers
toward whatever's currently underfilled. See `TARGETS` in the CLI script or
the `TARGETS` constant in the HTML file to adjust.

## Running the CLI

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-ant-...
python3 dora_generator_cli.py --count 1000 --output scenarios.json
```

- Saves incrementally — safe to interrupt and resume
- Run again with the same `--output` file to keep building toward quotas
  across multiple sessions
- `--count 0` prints a coverage summary against an existing file with no API
  calls and no key required
- `--delay` (default 0.3s) paces requests to stay under rate limits

## Known limitation: the browser tool's direct-generation button

`dora_generator.html`'s "Generate narrative" / "Generate 10 more" buttons
attempt a direct browser call to `api.anthropic.com`. **This only works when
the file is rendered inside Claude.ai's own sandboxed artifact panel** —
Anthropic's API doesn't allow direct cross-origin browser calls from an
arbitrary page (a security boundary, not a bug). Opened as a standalone local
file, it will hit a CORS error and fall back to a manual copy-prompt /
paste-result flow, which still works but isn't automated.

**For real batch generation, use the CLI script** — it has no such
restriction since it's a server-side-style call, not a browser fetch.

## What this dataset is for (and isn't)

This generates a **held-out evaluation and regression set** — narratives with
computed ground truth, for measuring a classification copilot's accuracy and
re-testing after prompt/model changes. It is explicitly **not** meant to be:

- **Retrieved at inference time (RAG).** Citing these synthetic narratives to
  an end user as "similar past incidents" would present fabricated scenarios
  as if they were real precedent.
- **Training data**, without a disjoint eval set. Fine-tuning on scenarios
  from the same generator you evaluate against teaches the model this
  generator's stylistic tics (e.g. narrative openers), not general incident
  reasoning, and silently inflates apparent accuracy.

The reputational-impact criterion (Article 9(2) / Article 2(a)–(d)) is
currently modeled as four flat booleans with no weighting — this is a known,
deliberate simplification. Turning it into something defensible requires a
separately-scoped expert-judgment rubric (a small gold-labeled set, ideally
cross-checked by a second independent rater and against real adjudicated
cases), which is out of scope for this generator and tracked separately.
