# SILKNET Version Archive

Historical versions recovered on 2026-12-17. Every archived SILKNET file here (`index.html`, `README.md`, and the ZIPs in `_archives/`) is an unmodified copy of the original artifact, verified by SHA-256; this index page is the only new document. The master application (v1.0) lives at the repository root as `index.html`; it is not duplicated in this folder.

## Versions

| Version | Time (IST) | Title | Folder | Files | Bytes (HTML) | Original ZIP |
|---|---|---|---|---|---|---|
| v0.1 | 14:48–14:49 | SILKNET — Network Resilience Lab | `v0.1-network-resilience-lab/` | `index.html`, `README.md` | 26,470 | `_archives/SILKNET_MVP_0.1.zip` |
| v0.2 | 14:56–14:59 | Networking Foundations | `v0.2-networking-foundations/` | `index.html`, `README.md` | 26,005 | `_archives/SILKNET_v0.2_Networking_Foundations.zip` |
| v0.3 | 15:14–15:15 | Integrated Networking Lab | `v0.3-integrated-networking-lab/` | `index.html`, `README.md` | 34,186 | `_archives/SILKNET_v0.3_Integrated_Networking_Lab.zip` |
| v0.4 | 15:18–15:19 | Adaptive Network Engineering Lab | `v0.4-adaptive-network-engineering-lab/` | `index.html`, `README.md` | 52,924 | `_archives/SILKNET_v0.4_Adaptive_Network_Engineering_Lab.zip` |
| v0.5 | ~15:19–15:27 (inferred) | — | **not recovered** | — | — | — |
| v0.6 | 15:26–15:27 | Advanced Systems & Research Lab | `v0.6-advanced-systems-research-lab/` | `index.html`, `README.md` | 80,174 | `_archives/SILKNET_v0.6_Advanced_Systems_Research_Lab.zip` |
| v0.7 | 15:34 | Web-Inspired Engineering Lab | `v0.7-web-inspired-engineering-lab/` | `index.html` | 88,851 | none existed |
| v0.8 | 15:38 | Engineering Learning Platform | `v0.8-engineering-learning-platform/` | `index.html` | 100,756 | none existed |
| v0.9 | 15:41 | Engineering Learning Platform | `v0.9-engineering-learning-platform/` | `index.html` | 106,019 | none existed |
| v1.0 | 15:45–15:53 | Engineering Learning Platform (User Manual + About) | repository root | `index.html`, `README.md` | 120,935 | `_archives/SILKNET_v1.0_User_Manual_About_Creator.zip` |

All versions are single self-contained HTML files (inline CSS + JavaScript, no external requests). Each opens directly in a browser.

## Notes

- **v0.5 is missing.** No ZIP, HTML or README for it exists on disk. The v0.6 README lists what v0.5 introduced — VLSM address planner, strict-priority QoS experiment, network incident command exercise, instructor session designer, printable classroom brief, assessment rubric, browser-local persistence — and all of those are present in v0.6 onward.
- **v0.7, v0.8, v0.9 exist only as loose HTML files.** No README or ZIP was ever saved for them.
- **v0.1 is a legacy application.** It was a Network Resilience Lab (draggable nodes, remove node/link, auto-layout, congestion/suspicious-node/cloud-outage scenarios, live metrics, event log, JSON report export). The v0.2 redesign dropped those features; they were not merged into v1.0.
- **v0.7 fixed a bug** present in v0.2–v0.6: `addDevice` named the first added device one number too high. The v0.2–v0.6 features are otherwise fully preserved in later versions (each step was additive until v1.0).
- **v0.9/v1.0 faculty gate** is a client-side demo gate, not real authentication (the access code is in the page source; v1.0's README documents this).
- `_archives/` holds the 6 original ZIP files exactly as produced (v0.1, v0.2, v0.3, v0.4, v0.6, v1.0).

## Provenance

| Artifact | Original path |
|---|---|
| ZIP archives | `D:\PORRAS DUMP\` |
| Loose HTML files | `D:\PORRAS DUMP\index.html`, `index (1..8).html` |
| Loose READMEs | `D:\PORRAS DUMP\README (1..4).md` |
| Screenshots (v0.9 ×9, v1.0 ×2) | `C:\Users\dolas\OneDrive\Pictures\Screenshots 1\Screenshot (1..11).png` → `assets/screenshots/` |

Full hashes, function diffs, and recovery details: `docs/RECOVERY_REPORT.md`, `docs/VERSION_HISTORY.md`, `docs/COMPARISON_REPORT.md`, `docs/ASSET_INVENTORY.md`.
