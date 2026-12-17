# SILKNET Version History

All recovered versions were produced on **2026-12-17** (local time IST, UTC+05:30). Times below are from file modification timestamps (local IST). Every recovered HTML is a single self-contained file (inline CSS + inline JavaScript, no external requests).

| Version | Time (IST) | Title | HTML bytes | README | Artifacts recovered |
|---|---|---|---|---|---|
| v0.1 (MVP 0.1) | 14:48–14:49 | SILKNET — Network Resilience Lab | 26,470 | 2,281 B | ZIP + loose `index.html` |
| v0.2 | 14:56–14:59 | SILKNET — Learn Networking by Building It | 26,005 | 1,256 B | ZIP + loose `index (1).html` |
| v0.3 | 15:14–15:15 | SILKNET — Learn Networking by Building It (Integrated Foundations Lab) | 34,186 | 2,112 B | ZIP + loose `index (2).html` + `README (1).md` |
| v0.4 | 15:18–15:19 | SILKNET v0.4 — Adaptive Network Engineering Lab | 52,924 | 2,133 B | ZIP + loose `index (3).html` + `README (2).md` |
| v0.5 | ~15:19–15:27 (inferred) | (no artifact recovered) | — | — | **MISSING** |
| v0.6 | 15:26–15:27 | SILKNET v0.6 — Advanced Systems & Research Lab | 80,174 | 3,097 B | ZIP + loose `index (4).html` + `README (3).md` |
| v0.7 | 15:34 | SILKNET v0.7 — Web-Inspired Engineering Lab | 88,851 | none | loose `index (5).html` only |
| v0.8 | 15:38 | SILKNET v0.8 — Engineering Learning Platform | 100,756 | none | loose `index (6).html` only |
| v0.9 | 15:41 | SILKNET v0.9 — Engineering Learning Platform | 106,019 | none | loose `index (7).html` only |
| v1.0 | 15:45–15:53 | SILKNET v1.0 — Engineering Learning Platform | 120,935 | 3,401 B | ZIP + loose `index (8).html` + `README (4).md` |

---

## v0.1 — Network Resilience Lab (MVP 0.1)

- **Artifact sources:** `D:\PORRAS DUMP\silknet\index.html` + `README.md` inside `SILKNET_MVP_0.1.zip`; loose duplicate `D:\PORRAS DUMP\index.html` (SHA-256 identical to the ZIP entry).
- **Main features:** Single-view SVG topology editor (default 8 nodes / 10 links); drag/move nodes; add node modal with role selection (Router, Server, Cloud, Gateway, Service); connect nodes; remove node/link; auto-layout; failure scenario injection (link failure, node failure, congestion/packet loss, suspicious node, shared dependency outage); traffic source/destination selection; BFS shortest-hop route finding and auto-reroute/recovery; live metrics (reachability %, delivery estimate, active nodes/links, route hops, recovery time); event log; JSON experiment report export.
- **UI/design:** Dark navy dashboard, SVG network canvas with glow effects, toolbar + side panels ("Simulation controls", "Live network metrics", "Route analysis", "Event log"). Branding: "SILKNET — NETWORK RESILIENCE LAB / MVP 0.1".
- **New simulations/modules:** Network resilience simulator with BFS pathfinding and failure injection.
- **Documentation:** README with features, limitations, local-run/Netlify/GitHub Pages deploy steps.
- **Missing/incomplete:** No lesson system, no persistence, no screenshots recovered, no ZIP aside from the final MVP archive. Several features were not carried forward into v0.2 (see comparison report).
- **Relationship:** Original standalone MVP. Superseded by the v0.2 redesign; preserved as a legacy application.

## v0.2 — Networking Foundations

- **Artifact sources:** `silknet-v02/index.html` + `README.md` inside `SILKNET_v0.2_Networking_Foundations.zip`; loose duplicate `D:\PORRAS DUMP\index (1).html`. Also currently at repo root of `D:\Projects\SILKNET` (from the earlier push).
- **Main features:** Sidebar dashboard with Learn / Network Lab / Challenges; 4 guided beginner lessons with quick checks, completion tracking and learning points (in memory); example topology (Computer, Switch, Router, Server, Backup router); add devices (up to 12), connect devices by selecting two nodes; BFS packet route; animated packet, hop count; fail selected link; restore links; toggle device availability; beginner redundancy challenge with knowledge check.
- **UI/design:** New dark blue dashboard layout (sidebar + cards + stat tiles + progress bar); responsive breakpoints at 900px and 520px. Branding "VERSION 0.2 · FOUNDATIONS".
- **New simulations/modules:** Lesson engine, quiz/feedback system, redesigned Network Lab, challenge quiz.
- **Documentation:** README with run instructions, feature list, educational limitations, deploy note.
- **Missing/incomplete:** Progress not persisted across reloads; `addDevice` naming off-by-one (first added device gets id 6 but label "… 7"); lesson page does not update the header title; v0.1 resilience-lab features removed (intentional redesign).
- **Relationship:** Full redesign/restart of SILKNET as a beginner learning platform; reuses only the graph/BFS pathfinding concept from v0.1.

## v0.3 — Integrated Networking Foundations Lab

- **Artifact sources:** `silknet-v03/index.html` + `README.md` inside `SILKNET_v0.3_Integrated_Networking_Lab.zip`; loose duplicates `index (2).html`, `README (1).md`.
- **Main features (added to v0.2):** IPv4 address, subnet mask and optional default gateway per device; IPv4 + contiguous mask validation; duplicate-IP conflict checks; network/broadcast address, prefix length and usable-host calculation; two extra lessons (IPv4 addressing/subnets/default gateway → 6 lessons total); endpoint configuration check and gateway requirement when destination is outside subnet; localStorage persistence (`silknet-progress-v03`, `silknet-lab-v03`).
- **UI/design:** Same overall v0.2 design; adds device configuration form with "Save device configuration" and "Calculate network" buttons; sidebar badge "VERSION 0.3 · INTEGRATED FOUNDATIONS".
- **New simulations/modules:** IPv4/subnet calculator and configuration validator integrated into the shared lab.
- **Documentation:** README rewritten for the integrated lab, with explicit educational limitations.
- **Missing/incomplete:** `addDevice` naming off-by-one still present; no README/version-specific docs for later versions beyond v0.3.
- **Relationship:** Direct extension of v0.2; all v0.2 functions retained.

## v0.4 — Adaptive Network Engineering Lab

- **Artifact sources:** `silknet-v04/index.html` + `README.md` inside `SILKNET_v0.4_Adaptive_Network_Engineering_Lab.zip`; loose duplicates `index (3).html`, `README (2).md`.
- **Main features (added to v0.3):** 5-question skill diagnostic recommending Foundation / Engineering / Advanced tracks (non-locking, persisted in `silknet-track-v04`); Engineering Studio with tabs: Packet Inspector (illustrative TCP web / UDP voice / DNS encapsulation), VLAN Segmentation lab, Weighted Route Selection (configurable link costs), Performance Lab (serialization delay, latency estimate, loss-adjusted rate); Engineering Missions (campus segmentation, branch connectivity, resilience under failure) with reasoning submission and review rubric; progress/lab persisted under `silknet-progress-v04`, `silknet-lab-v04`; legacy v0.3 storage keys read.
- **UI/design:** Nav extended to Learn, Network Lab, Engineering Studio, Missions, Skill Check, Starter Challenge; tabbed studio panel; mission cards.
- **New simulations/modules:** Skill diagnostic, Packet Inspector, VLAN segmentation, weighted route comparison, performance calculator, engineering missions.
- **Documentation:** README with "Preserved from v0.3" / "Added in v0.4" sections and limitations.
- **Missing/incomplete:** `addDevice` naming off-by-one persists.
- **Relationship:** Direct extension of v0.3; all functions retained.

## v0.5 — NOT RECOVERED

- **Artifact sources:** None found anywhere on C: or D: (including temp, OneDrive, Recycle Bin, archives). No ZIP, HTML, or README recovered.
- **Evidence:** v0.6 README states "Preserved from v0.5" and lists: VLSM address planner, strict-priority QoS experiment, network incident command exercise, instructor session designer, printable classroom brief, assessment rubric, browser-local persistence.
- **Inferred features:** VLSM planner, QoS queue priority experiment, incident command exercise, instructor tools (session designer, printable brief, rubric).
- **Missing/incomplete:** Entire artifact missing; likely overwritten/not saved separately. Its features are present in v0.6 and later versions, so no feature loss is evident.
- **Relationship:** Intermediate step between v0.4 and v0.6.

## v0.6 — Advanced Systems & Research Lab

- **Artifact sources:** `SILKNET_v0.6/index.html` + `README.md` inside `SILKNET_v0.6_Advanced_Systems_Research_Lab.zip`; loose duplicates `index (4).html`, `README (3).md`.
- **Main features (added):** Advanced Lab — VLSM address planner (largest-first allocation), QoS strict-priority queue experiment, network incident command exercise; Systems Lab — TCP Reno-style congestion-window experiment (slow start, AIMD, loss, chart), M/M/1 queueing model (utilization, W, Wq, L, Lq, unstable-case detection, chart), digital modulation/BER explorer (BPSK/QPSK/16-QAM/64-QAM, AWGN approximation, chart); experiment notebook with CSV export and clear; Instructor session designer, printable classroom brief, copy brief, assessment rubric (100 marks), research prompts; localStorage keys `silknet-teaching-plan-v06`, `silknet-research-runs-v06`.
- **UI/design:** Nav extended with Advanced Lab, Systems Lab, Instructor; new chart SVGs and research forms.
- **New simulations/modules:** VLSM planner, QoS, incident command, TCP congestion experiment, M/M/1 queueing model, BER explorer, research notebook, instructor session designer.
- **Documentation:** README expanded to v0.6 with model limitations and classroom/research guidance.
- **Missing/incomplete:** `addDevice` naming off-by-one persists; no separate v0.5 artifact.
- **Relationship:** Direct extension of v0.4/v0.5; all functions retained.

## v0.7 — Web-Inspired Engineering Lab

- **Artifact sources:** Loose file only: `D:\PORRAS DUMP\index (5).html`. No ZIP, no README.
- **Main features:** Functionally identical to v0.6 (same 53 buttons, same modules and functions). No features added or removed.
- **UI/design:** Complete visual rebrand: green "web-inspired" theme, inline spider-web logo SVG, CSS data-URI web patterns, redesigned sidebar/hero with "WEB-INSPIRED ENGINEERING LAB" badge, VERSION 0.7 · WEB.
- **Bug fix:** `addDevice` rewritten with `const id = nextId++`, fixing the off-by-one device label present in v0.2–v0.6.
- **Documentation:** None (no README recovered for v0.7).
- **Missing/incomplete:** No README or ZIP archived at the time.
- **Relationship:** Visual redesign + bugfix of v0.6; functional baseline for v0.8–v1.0.

## v0.8 — Engineering Learning Platform

- **Artifact sources:** Loose file only: `D:\PORRAS DUMP\index (6).html`. No ZIP, no README.
- **Main features (added):** Student/Teacher role switch (`setRole`, persisted in localStorage `silknet-role`); Teacher home page ("Teach the system. Let students challenge it."); teacher-only sections for teaching approach, 60-minute classroom flow, assessment checklist; Instructor renamed "Teaching tools"; nav items filtered by `data-audience`; Student role sees skill check/challenge; teacher role redirected away from them; role persists across reloads.
- **UI/design:** Role toggle buttons at top; teacher hero/home layout; nav "Learning home" / "Teacher home".
- **New simulations/modules:** Teacher workspace (role-based view of existing Instructor/teaching tools), role-aware navigation.
- **Bug fixes/regressions:** None observed; all prior functions retained (adds `setRole`).
- **Documentation:** None (no README recovered).
- **Missing/incomplete:** No README or ZIP archived.
- **Relationship:** Extends v0.7 with dual student/teacher roles.

## v0.9 — Engineering Learning Platform

- **Artifact sources:** Loose file only: `D:\PORRAS DUMP\index (7).html`. No ZIP, no README. Screenshots 1–9 were taken of this version in the browser at 15:50 IST.
- **Main features (added):** Faculty sign-in modal (`openFacultyLogin`, `closeFacultyLogin`, `unlockFaculty`, `exitFaculty`); client-side demo gate with an access code embedded in page source (explicitly documented later as demo-only, not real authentication); `sessionStorage` key `silknet-faculty-session`; "Faculty access"/"Exit faculty workspace" entry; Student/Teacher toggle and localStorage `silknet-role` removed; faculty role no longer persists across browser sessions.
- **UI/design:** Modal gate overlay, blurred background, "RESTRICTED WORKSPACE / Faculty sign in" dialog; nav "Teaching tools" & faculty entry; branding "VERSION 0.9 · ENGINEERING LEARNING PLATFORM".
- **New simulations/modules:** No new labs; access-control/demo-gate workflow around the existing teacher tools.
- **Documentation:** None (no README recovered).
- **Missing/incomplete:** No README or ZIP archived.
- **Relationship:** Refines v0.8's role split into a session-scoped faculty gate; all content modules retained.

## v1.0 — Engineering Learning Platform (Recommended Master)

- **Artifact sources:** `SILKNET_v1.0/index.html` + `README.md` inside `SILKNET_v1.0_User_Manual_About_Creator.zip`; loose duplicates `index (8).html`, `README (4).md`. Screenshots 10–11 were taken of this version at 15:50–15:51 IST.
- **Main features (added):** In-app **User Manual** page (recommended learning sequence, workspace descriptions, "how to read a simulation result", worked examples for failover, subnetting, VLAN separation, VLSM, M/M/1, TCP congestion window, troubleshooting checklist) and **About SILKNET** page (creator Poras Dolas, motivation, spider-web idea, goals, what the project is/is not); quick links in sidebar to manual and About page.
- **UI/design:** Same green web-inspired platform UI as v0.7–v0.9; footer quick links; VERSION 1.0 · ENGINEERING LEARNING PLATFORM.
- **Modules:** All modules from v0.6–v0.9 preserved: 6 lessons, Network Lab with IPv4/subnets/persistence, Skill Check, Engineering Studio, Missions, Starter Challenge, Advanced Lab, Systems Lab, Teaching tools/Faculty gate, plus new User Manual and About.
- **Bug fixes/regressions:** No function removals; runtime smoke test clean. Note: v0.2's `addDevice` off-by-one bug is already fixed (since v0.7).
- **Documentation:** README adds "What's new in v1.0", example values, detailed limitations, deployment note. Note: README line "It has not been deployed to a public URL in this release" reflects the state when v1.0 was packaged.
- **Missing/incomplete:** No v0.1 resilience-lab features (drag/move, remove node, etc.) — preserved separately in v0.1 archive. Faculty gate is demo-only client-side (acknowledged in README).
- **Relationship:** Final and most complete version; strict superset of v0.2–v0.9 functionality. Recommended master app.
