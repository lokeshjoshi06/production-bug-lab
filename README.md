# Production Bug Lab

Interactive, browser-only incident simulator covering real-world system design, SQL concurrency, and production AI failure modes.

**Live demo:** https://lokeshjoshi06.github.io/production-bug-lab/

## Included Scenarios (Free Edition)
1. **Saved. 200ms Later: Gone.** — Read-after-write replica lag
2. **Both Read 'Safe'. Both Broke the Rule.** — Write skew under Snapshot Isolation
3. **Expired Lease. Duplicate Charge.** — Fencing tokens vs GC pauses
4. **"You're Right, Let Me Fix It."** — AI agent sycophancy & paired evals

## How It Works
- Single self-contained `index.html` file — zero backend, zero build step, works offline.
- Scenarios are stored in one JSON array (`SCENARIOS`) so new incidents can be added without changing the UI.

Built by [Lokesh Joshi (@LokeshJoshi_06)](https://x.com/LokeshJoshi_06) · [Topmate](https://topmate.io/lokeshjoshi_06)
