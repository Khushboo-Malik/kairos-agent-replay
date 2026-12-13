# Visual Agent Replay Scrubber & 1-Click Takeover

> **Live Demo:** https://khushboo-malik.github.io/kairos-agent-replay/

> **Unofficial concept by Khushboo Malik for Kairos Health.** Built with synthetic sample data only (no real PHI or live credentials).

> I was checking out Kairos Health's prior auth agents and HealthOpsBench demos and realized human handoffs would be much faster if you could visually replay the agent's portal steps instead of reading logs. So I built a quick prototype adding a visual replay scrubber and one click takeover right into the run view. Would love to hear what you think!

## What It Demonstrates
- **5-second visual replay:** Watch the agent cursor pull data from the EHR Chart and populate the Payer Portal instead of scanning raw text logs.
- **1-click field takeover:** When the agent pauses on a conflicting field, click directly on the highlighted field to resolve and resume submission.
- **Two synthetic outpatient neurology runs:**
  1. `PA-2026-0412 · Brain MRI` (`CPT 70553`) — chart vs. scanned insurance card subscriber mismatch.
  2. `PA-2026-0419 · Aimovig CGRP` — superbill unspecified ICD-10 (`G43.909`) vs. progress note chronic migraine (`G43.709`).

## Run Locally
Open `index.html` directly in any browser (zero build steps or external dependencies).
