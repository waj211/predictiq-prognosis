![PredictIQ Prognosis](assets/banner.svg)

# PredictIQ Prognosis

Prediction-market intelligence: briefings and picks across Kalshi, Polymarket and Robinhood, with a memory system that lets the analysis improve between sessions. Built by William Johnson.

## Memory and dreaming (CE-FDE)

The prediction swarm originally re-derived everything each session. I wrapped it in a context-engineering memory layer so it accumulates what it learns:

- Session outputs (picks, confidence, signals, resolutions) are written to a session scratch tier
- An out-of-band "dreaming" pass verifies, organizes, enriches, prunes and distills them into a curated store
- Promotion is gated; pinned calibration rules are immutable to dreaming; every change is journaled and can be rolled back
- The integration is governed by a ratified contract of 7 binary gates and 5 memory domains: pick accuracy, calibration rules, platform behavior, volume and ICC patterns, and a resolution tracker
- 20 regression probes guard against silent loss of knowledge; the trigger fires after 3 unverified sessions

See `CONTRACT.md` and `RUNBOOK.md` in the Replit workspace for the full specification.

## Stack

React and TypeScript frontend, Express API, Python service, pnpm monorepo, Drizzle ORM.

## Related

The Prognosis market set feeds my VYRANEX prediction-market trading bot.

## Status

Developed in Replit. This repository holds the project overview; source is synced from the Replit workspace.

More of my work: https://github.com/waj211
