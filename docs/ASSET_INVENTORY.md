# SILKNET Asset Inventory

Recovered 2026-12-17. Originals were left in place; copies were written to `D:\SILKNET_RECOVERY\assets`.

## Screenshots (11 recovered, 1920×1080 PNG)

Source folder: `C:\Users\dolas\OneDrive\Pictures\Screenshots 1\`
All were captured 15:50:22–15:51:25 IST. Browser shows `file:///D:/PORRAS%20DUMP/index%20(7).html` (v0.9) for screenshots 1–9 and `index (8).html` (v1.0) for screenshots 10–11.

| Copy in archive (`assets/screenshots/`) | Original file | Version | View / module | Bytes | SHA-256 (first 16) |
|---|---|---|---|---|---|
| v0.9-01-learning-home.png | Screenshot (1).png | v0.9 | Learning home | 736,082 | cedb92ec5a444497 |
| v0.9-02-network-lab.png | Screenshot (2).png | v0.9 | Network Lab | 789,942 | 597edad1bc01b4ce |
| v0.9-03-engineering-studio.png | Screenshot (3).png | v0.9 | Engineering Studio — Packet Inspector | 681,378 | 45042333e02b3948 |
| v0.9-04-missions.png | Screenshot (4).png | v0.9 | Mission Control (Missions) | 813,611 | 040cf2c3f03cef49 |
| v0.9-05-advanced-lab.png | Screenshot (5).png | v0.9 | Advanced Network Engineering Lab | 711,091 | b7aed3ce9b5b9104 |
| v0.9-06-systems-lab.png | Screenshot (6).png | v0.9 | Advanced Systems & Research Lab | 746,109 | 23b78c3a82c27024 |
| v0.9-07-skill-check.png | Screenshot (7).png | v0.9 | Skill Check | 755,032 | 245998ab3153e18f |
| v0.9-08-starter-challenge.png | Screenshot (8).png | v0.9 | Starter Challenge | 743,300 | 7612e2c76ffea182 |
| v0.9-09-faculty-sign-in.png | Screenshot (9).png | v0.9 | Faculty sign in modal | 448,772 | 5451d1f909b73b1c |
| v1.0-10-user-manual.png | Screenshot (10).png | v1.0 | User Manual | 792,474 | 0a1d032c2eec0c45 |
| v1.0-11-about-silknet.png | Screenshot (11).png | v1.0 | About SILKNET | 896,116 | 4159f2e74da5b55b |

Full hashes, dimensions and timestamps are in `assets/screenshots/MANIFEST.json`.

Excluded: `Screenshot (403).png` (PeopleSpark Daily Timesheet Submission page, 10:07 IST) — unrelated to SILKNET, left untouched.

No screenshots were found for v0.1–v0.8.

## Embedded graphics (inside the original HTML files — not separate files)

No standalone logo, banner, diagram, or image files exist; all graphics are embedded:

| Version | Inline SVG | CSS data-URI graphics | Notes |
|---|---|---|---|
| v0.1 | 1 | 0 | Interactive SVG network topology canvas with glow filter |
| v0.2–v0.4 | 1 | 0 | SVG `wires` layer for the network lab |
| v0.6 | 4 | 0 | `wires`, TCP congestion chart, M/M/1 queue chart, BER chart containers |
| v0.7 | 5 | 4 | + spider-web logo SVG; web-pattern CSS backgrounds introduced |
| v0.8–v1.0 | 5 | 5 | spider-web logo SVG, wires, TCP/M/M/1/BER charts, CSS web backgrounds |

- No base64 raster images or external fonts/URLs in any version.
- The v1.0 "User Manual" is embedded as an in-app page (no separate manual PDF/DOC was generated or found).

## Documentation / README files

| Version | Original file | Bytes | SHA-256 (first 16) |
|---|---|---|---|
| v0.1 | README.md (in `SILKNET_MVP_0.1.zip`) | 2,281 | 96343637220bbdf0 |
| v0.2 | README.md (in `SILKNET_v0.2_Networking_Foundations.zip`) | 1,256 | 21883c4b5e5214c2 |
| v0.3 | README.md (in zip) = `README (1).md` | 2,112 | ecd6ea8bd1ba19cb |
| v0.4 | README.md (in zip) = `README (2).md` | 2,133 | b03d43566462b581 |
| v0.6 | README.md (in zip) = `README (3).md` | 3,097 | 6b38eb3aef221d68 |
| v1.0 | README.md (in zip) = `README (4).md` | 3,401 | bb65fe3baa88132c |

Unrelated: `D:\PORRAS DUMP\README.md` (7,930 B, SHA-256 prefix `55d170f97663ca9c`) is the README for `stable-audio-tools`, not SILKNET; excluded from recovery.

Missing READMEs: v0.5 (artifact missing), v0.7, v0.8, v0.9 (no README files ever found).

## Original ZIP archives (6 inspected, all in `D:\PORRAS DUMP`)

| ZIP | Bytes | SHA-256 (first 16) | Contents |
|---|---|---|---|
| SILKNET_MVP_0.1.zip | 10,595 | 5c80819a0c405c40 | silknet/index.html, silknet/README.md |
| SILKNET_v0.2_Networking_Foundations.zip | 10,301 | b0deff072c8cd458 | silknet-v02/index.html, README.md |
| SILKNET_v0.3_Integrated_Networking_Lab.zip | 13,182 | 19b8c6aae9d67012 | silknet-v03/index.html, README.md |
| SILKNET_v0.4_Adaptive_Network_Engineering_Lab.zip | 18,617 | fb46334d125d3173 | silknet-v04/index.html, README.md |
| SILKNET_v0.6_Advanced_Systems_Research_Lab.zip | 28,665 | d81c1d50bbd942a9 | SILKNET_v0.6/index.html, README.md |
| SILKNET_v1.0_User_Manual_About_Creator.zip | 40,199 | 7eca63b9a2df560d | SILKNET_v1.0/index.html, README.md |

No ZIP archives exist for v0.5, v0.7, v0.8 or v0.9.

## Historical loose source files (`D:\PORRAS DUMP`)

| Loose file | Bytes | SHA-256 (first 16) | Identical version |
|---|---|---|---|
| index.html | 26,470 | 5bf5def011aef3a0 | v0.1 (ZIP entry identical) |
| index (1).html | 26,005 | e7f2a71ca393386f | v0.2 |
| index (2).html | 34,186 | 1e6912d3e7fb7ffd | v0.3 |
| index (3).html | 52,924 | 1f50934cb343bb57 | v0.4 |
| index (4).html | 80,174 | 37153ee3307e8b5e | v0.6 |
| index (5).html | 88,851 | c4b9960a6b3d424c | v0.7 (only source) |
| index (6).html | 100,756 | 5a1c9a3fef768ebc | v0.8 (only source) |
| index (7).html | 106,019 | 961fe5eba24a00a3 | v0.9 (only source) |
| index (8).html | 120,935 | 977203f56edf994f | v1.0 |
| README (1).md | 2,112 | ecd6ea8bd1ba19cb | v0.3 |
| README (2).md | 2,133 | b03d43566462b581 | v0.4 |
| README (3).md | 3,097 | 6b38eb3aef221d68 | v0.6 |
| README (4).md | 3,401 | bb65fe3baa88132c | v1.0 |

## Working/derived copies (not originals)

- `D:\Projects\SILKNET\` — v0.2 copy from the previous push (duplicate of v0.2).
- `C:\Users\dolas\AppData\Local\Temp\opencode\` — scan/analysis scripts, temp extraction and headless-browser test output (derived).
- `D:\SILKNET_RECOVERY\` — recovery workspace with copies, reports, preservation archive and proposed master.
