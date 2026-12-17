# SILKNET Historical Recovery Report

Recovery date: **2026-12-17** (IST, UTC+05:30). Prepared from working copies in `D:\SILKNET_RECOVERY`; no original file was modified, renamed or deleted, and no code was merged.

## Summary

| Item | Result |
|---|---|
| Original SILKNET files discovered | **30** (6 ZIP archives, 9 loose HTML, 4 loose READMEs, 11 screenshots) |
| Versions identified | **10** (v0.1 – v1.0) |
| Versions recovered | **9** (v0.1, v0.2, v0.3, v0.4, v0.6, v0.7, v0.8, v0.9, v1.0) |
| Versions missing | **1** (v0.5 — no artifact found anywhere) |
| ZIP archives inspected | **46** ZIPs scanned (6 contain SILKNET); **6** SILKNET ZIPs opened and verified; **223** other archive-type candidates checked — none SILKNET |
| Screenshots / images recovered | **11** PNG screenshots (9 from v0.9, 2 from v1.0) |
| Standalone diagrams / logos recovered | **0** (all graphics are inline SVG / CSS data-URI inside the HTML files) |
| Duplicate pairs | **10** loose-vs-ZIP byte-identical pairs (6 HTML + 4 READMEs) |
| Damaged / corrupted files | **None** |
| Recommended master | **v1.0**, byte-identical, as repository-root `index.html` |
| GitHub status | **Not pushed** — awaiting approval |

## Scope and method

1. Scanned `C:\Users\dolas` and `D:\` (~286,954 files) for SILKNET artifacts: names, timestamps (all known versions were made on 2026-12-17 between 14:48 and 15:53 IST), and content signatures. OneDrive was covered; both Recycle Bins were empty; temp folders were checked.
2. Inspected every ZIP found on both drives (46 total). Exactly 6 contain SILKNET: the 6 releases from `D:\PORRAS DUMP` (v0.1, v0.2, v0.3, v0.4, v0.6, v1.0). No differently-named or hidden SILKNET ZIP exists.
3. Checked 223 other archive-type files (`.7z`, `.rar`, `.tar`, `.gz`, `.tgz`, `.bz2`, `.xz`, `.cab`). The only one in `D:\PORRAS DUMP` (`run_.7z`, website screenshots) is unrelated. None contain SILKNET.
4. Extracted each archive into working copies, matched loose files by SHA-256 hash, and produced the version timeline and per-version feature/function diffs.
5. Verified every recovered HTML and README: UTF-8, LF line endings, no BOM or mojibake, JavaScript syntax, DOM ID references, inline handler definitions, and headless Microsoft Edge runtime tests (0 exceptions in all 9 HTML versions; role- and faculty-gated pages verified with the gate active).
6. Copied all preserved artifacts to `D:\SILKNET_RECOVERY` and staged the proposed GitHub contents in `D:\SILKNET_RECOVERY\master`.

## Version timeline

All timestamps are local IST, taken from original file modification times.

| Version | Time (IST) | Title | HTML bytes | Artifacts recovered | README |
|---|---|---|---|---|---|
| v0.1 (MVP 0.1) | 14:48–14:49 | SILKNET — Network Resilience Lab | 26,470 | ZIP `SILKNET_MVP_0.1.zip` + loose `index.html` | inside ZIP only |
| v0.2 | 14:56–14:59 | SILKNET — Learn Networking by Building It (Networking Foundations) | 26,005 | ZIP `SILKNET_v0.2_Networking_Foundations.zip` + loose `index (1).html` | inside ZIP only |
| v0.3 | 15:14–15:15 | Integrated Networking Lab | 34,186 | ZIP + loose `index (2).html` + `README (1).md` | ZIP + loose duplicate |
| v0.4 | 15:18–15:19 | Adaptive Network Engineering Lab | 52,924 | ZIP + loose `index (3).html` + `README (2).md` | ZIP + loose duplicate |
| v0.5 | ~15:19–15:27 (inferred) | — | — | **NOT FOUND** | — |
| v0.6 | 15:26–15:27 | Advanced Systems & Research Lab | 80,174 | ZIP + loose `index (4).html` + `README (3).md` | ZIP + loose duplicate |
| v0.7 | 15:34 | Web-Inspired Engineering Lab | 88,851 | loose `index (5).html` only | none recovered |
| v0.8 | 15:38 | Engineering Learning Platform | 100,756 | loose `index (6).html` only | none recovered |
| v0.9 | 15:41 | Engineering Learning Platform | 106,019 | loose `index (7).html` only | none recovered |
| v1.0 | 15:45–15:53 | Engineering Learning Platform (User Manual + About SILKNET) | 120,935 | ZIP `SILKNET_v1.0_User_Manual_About_Creator.zip` + loose `index (8).html` + `README (4).md` | ZIP + loose duplicate |

Source locations: all 6 ZIPs, 9 loose HTML files and 4 loose READMEs were in `D:\PORRAS DUMP`; the 11 screenshots were in `C:\Users\dolas\OneDrive\Pictures\Screenshots 1\`. No SILKNET files were found on any other path, in the Recycle Bin, or in temp folders.

## Version lineage (short)

- **v0.1** — standalone dark dashboard "Network Resilience Lab": draggable SVG topology, add/remove nodes & links, auto-layout, failure scenarios (link, node, congestion, suspicious node, shared cloud outage), JSON report export, live metrics, event log, auto-reroute/recovery.
- **v0.2** — full redesign into a beginner learning platform: sidebar with Learn / Network Lab / Challenges, 4 lessons + quizzes, device cards, packet-route animation. v0.1 resilience features were intentionally dropped (reported below).
- **v0.3** — adds IPv4/subnet configuration & validation, 2 lessons (6 total), localStorage persistence.
- **v0.4** — adds Skill Check diagnostic, Engineering Studio (Packet Inspector, VLAN, Weighted Route Selection, Performance Lab), Missions, track recommendation.
- **v0.5** — **missing.** v0.6 README records that it introduced: VLSM address planner, strict-priority QoS experiment, network incident command exercise, instructor session designer, printable classroom brief, assessment rubric, browser-local persistence. All of these features exist in v0.6 onward, so no feature loss is evident.
- **v0.6** — adds Advanced Lab (VLSM, QoS, incident command), Systems Lab (TCP Reno-style congestion window, M/M/1 queueing model, digital modulation/BER explorer, SVG charts), experiment notebook with CSV export, Instructor tools (session designer, printable brief, rubric).
- **v0.7** — visual rebrand to green "Web-Inspired Engineering Lab" theme (inline spider-web logo, CSS web patterns); no functional additions. **Fixes the `addDevice` off-by-one naming bug** present in v0.2–v0.6.
- **v0.8** — adds persistent Student/Teacher role toggle (`silknet-role`), Teacher home and role-filtered navigation.
- **v0.9** — replaces the role toggle with a session-scoped faculty sign-in modal (`sessionStorage` `silknet-faculty-session`); the access code is client-side and demo-only.
- **v1.0** — adds the in-app User Manual (worked examples, how to read results, troubleshooting) and About SILKNET pages, sidebar quick links. No code regressions; most complete version.

Code comparisons, function/ID growth tables, and per-module "best version" notes are in `docs/COMPARISON_REPORT.md`. Full per-version details are in `docs/VERSION_HISTORY.md`.

## Assets recovered

- **11 PNG screenshots** (1920×1080), all recovered and renamed descriptively in `assets/screenshots/`, with `MANIFEST.json` (original filename, version, view, dimensions, bytes, full SHA-256):
  - v0.9 (9): Learning home, Network Lab, Engineering Studio, Missions, Advanced Lab, Systems Lab, Skill Check, Starter Challenge, Faculty sign-in.
  - v1.0 (2): User Manual, About SILKNET.
  - Captured 15:50:22–15:51:25 IST from the local `file://` pages.
  - No screenshots exist for v0.1–v0.8.
- **Embedded graphics only:** every version is a single self-contained HTML file with inline SVG and (from v0.7) CSS data-URI backgrounds. No standalone logo, banner or diagram files exist anywhere; v1.0's "User Manual" is an in-app page, not a separate document.
- Excluded as unrelated: `Screenshot (403).png` (PeopleSpark timesheet) and `D:\PORRAS DUMP\README.md` (stable-audio-tools README).

## Duplicates and related copies

- **10 byte-identical loose-vs-ZIP pairs:** HTML for v0.1, v0.2, v0.3, v0.4, v0.6, v1.0; README for v0.3, v0.4, v0.6, v1.0.
- `D:\Projects\SILKNET\index.html` and `README.md` are a copy of v0.2 from the earlier push (not an original source).
- `D:\SILKNET_RECOVERY\working`, `loose_files`, `archive`, `assets`, `master` and the temp scripts are derived copies made during this recovery; originals were never touched.
- All hashes are listed in `docs/ASSET_INVENTORY.md` and `assets/screenshots/MANIFEST.json`.

## Missing, incomplete or dropped

| Item | Status |
|---|---|
| v0.5 artifact (HTML/ZIP/README) | **Not recovered** — does not exist anywhere on disk. Features are present in v0.6+. |
| README for v0.7, v0.8, v0.9 | Never saved / not found. |
| ZIP archives for v0.7, v0.8, v0.9 | Never produced / not found. |
| Screenshots for v0.1–v0.8 | Not found. |
| v0.1 features not carried into v1.0 | Deliberately dropped in the v0.2 redesign; preserved only in the v0.1 archive. See list below. |
| Damaged or corrupted files | **None.** All recovered HTML/READMEs pass UTF-8, syntax, ID-reference, handler and headless-browser runtime checks with 0 exceptions. |

**v0.1 features absent from v1.0 (reported, not merged):** drag/move nodes, remove node, remove link, auto-layout, congestion/packet-loss scenario, suspicious node, shared cloud outage, Cloud/Gateway/Service node roles, traffic source/destination selection, live metrics, event log, JSON experiment report export, separate Inject failure / Auto-reroute / Recover all controls. They remain available in `versions/v0.1-network-resilience-lab/`.

**Known quirks by version:** `addDevice` off-by-one device naming in v0.2–v0.6 (fixed in v0.7); progress not persisted in v0.2 (added v0.3); faculty gate is a client-side demo only (acknowledged in v1.0 README).

## Preservation

- Originals remain untouched in `D:\PORRAS DUMP` and `C:\Users\dolas\OneDrive\Pictures\Screenshots 1`.
- `D:\SILKNET_RECOVERY\archive` holds copies of the 6 original ZIPs; `working`, `loose_files`, `assets`, `analysis` hold the extracted copies, renamed screenshots and reports.
- A single conservation archive is written to `D:\SILKNET_RECOVERY\archive\SILKNET_Historical_Archive_v0.1-v1.0_2026-12-17.zip` containing the original ZIPs, extracted working copies, loose file copies, screenshots, analysis reports and the proposed master staging.
- Every copied file's SHA-256 was compared with its source; all match.

## Recommended master

**v1.0, byte-identical** (SHA-256 starts `977203f56edf994f`) becomes the repository-root `index.html`. It is the latest, most complete version, preserves all functionality from v0.2 through v0.9, and adds the User Manual and About pages. No code was merged; v0.1 stays available as a legacy app.

## Proposed GitHub repository contents

Target: `https://github.com/Dolasp/SILKNET` (public, `main`). The repo currently holds only v0.2 at its root from the earlier push (commit `cee1cc4d`); the update below would be committed on top — **not pushed until you approve**.

```
/
├── index.html                         # SILKNET v1.0 — master app (byte-identical to original v1.0)
├── README.md                          # v1.0 README + repository contents + version archive
├── docs/
│   ├── RECOVERY_REPORT.md             # this report
│   ├── VERSION_HISTORY.md             # timeline + per-version features, UI, docs, issues
│   ├── COMPARISON_REPORT.md           # function/DOM diffs, bug fixes, best-version-by-module
│   └── ASSET_INVENTORY.md             # screenshots, embedded graphics, hashes, duplicates
├── assets/
│   └── screenshots/                   # 11 recovered PNGs (9 v0.9, 2 v1.0) + MANIFEST.json
└── versions/
    ├── README.md                      # version table, provenance, missing-version notes
    ├── v0.1-network-resilience-lab/   # index.html + README.md
    ├── v0.2-networking-foundations/   # index.html + README.md
    ├── v0.3-integrated-networking-lab/# index.html + README.md
    ├── v0.4-adaptive-network-engineering-lab/ # index.html + README.md
    ├── v0.6-advanced-systems-research-lab/    # index.html + README.md
    ├── v0.7-web-inspired-engineering-lab/     # index.html (no README existed)
    ├── v0.8-engineering-learning-platform/    # index.html (no README existed)
    ├── v0.9-engineering-learning-platform/    # index.html (no README existed)
    └── _archives/                     # the 6 original ZIPs, unmodified
```

No `v0.5` folder is included because no v0.5 artifact was recovered.

## Pending approval

Nothing has been pushed. On approval, `D:\SILKNET_RECOVERY\master` will be published to `Dolasp/SILKNET` (commit on `main`) and the updated README/version archive verified on GitHub.
