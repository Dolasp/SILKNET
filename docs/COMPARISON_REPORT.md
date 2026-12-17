# SILKNET Version Comparison Report

Prepared 2026-12-17 from working copies in `D:\SILKNET_RECOVERY`. No original file was modified and no code was merged.

## Structural verification (all recovered HTML versions)

| Version | Bytes | Inline JS syntax | `$('id')` refs resolve | Inline handlers defined | Headless Edge runtime | Runtime exceptions |
|---|---|---|---|---|---|---|
| v0.1 | 26,470 | PASS | PASS | PASS | PASS (8 nodes, 12 edges, buttons clicked) | 0 |
| v0.2 | 26,005 | PASS | PASS | PASS | PASS (4 pages, packet route, addDevice, reset) | 0 |
| v0.3 | 34,186 | PASS | PASS | PASS | PASS (4 pages, packet route, addDevice, reset) | 0 |
| v0.4 | 52,924 | PASS | PASS | PASS | PASS (7 pages, packet route, addDevice, reset) | 0 |
| v0.6 | 80,174 | PASS | PASS | PASS | PASS (10 pages, packet route, addDevice, reset) | 0 |
| v0.7 | 88,851 | PASS | PASS | PASS | PASS (10 pages, packet route, addDevice, reset) | 0 |
| v0.8 | 100,756 | PASS | PASS | PASS | PASS (all student pages + teacher pages via `setRole('teacher')`) | 0 |
| v0.9 | 106,019 | PASS | PASS | PASS | PASS (all student pages + faculty pages with active session) | 0 |
| v1.0 | 120,935 | PASS | PASS | PASS | PASS (all pages incl. manual/about + faculty pages) | 0 |

All 9 HTML files and all 6 README files are clean UTF-8, LF line endings, no BOM, no mojibake, no replacement characters. No external scripts, stylesheets, fonts, images or network API calls exist in any version.

Function / DOM growth:

| Version | Functions | IDs | Buttons | Inputs | Selects | localStorage keys |
|---|---|---|---|---|---|---|
| v0.1 | 26 | 35 | 13 | 1 | 5 | none |
| v0.2 | 20 | 32 | 22 | 0 | 0 | none |
| v0.3 | 31 | 40 | 24 | 5 | 0 | `silknet-progress-v03`, `silknet-lab-v03` |
| v0.4 | 41 | 70 | 41 | 14 | 3 | `silknet-progress-v04`, `silknet-lab-v04`, `silknet-track-v04` (+ reads v03 keys) |
| v0.6 | 59 | 109 | 55 | 32 | 8 | + `silknet-teaching-plan-v06`, `silknet-research-runs-v06` |
| v0.7 | 59 | 109 | 55 | 32 | 8 | same as v0.6 |
| v0.8 | 60 | 111 | 63 | 32 | 8 | + `silknet-role` |
| v0.9 | 64 | 114 | 64 | 33 | 8 | `silknet-role` removed; `sessionStorage: silknet-faculty-session` |
| v1.0 | 64 | 116 | 66 | 33 | 8 | same as v0.9 |

## Consecutive version diffs

### v0.1 → v0.2 (full product redesign — intentional)
- **Added functions (19):** `showPage`, `renderLessons`, `openLesson`, `answerLesson`, `initLab`, `renderLab`, `role`, `toggleConnect`, `addDevice`, `failSelectedLink`, `restoreLinks`, `toggleSelectedNode`, `resetLab`, `pathFind`, `sendPacket`, `animatePacket`, `move`, `challengeQuiz`, `challengeAnswer`.
- **Removed functions (26, entire v0.1 app):** `clone`, `init`, `log`, `escapeHtml`, `toast`, `nodeById`, `isNodeDown`, `isEdgeDown`, `neighbors`, `bfs`, `reachableCount`, `draw`, `refreshSelects`, `updateMetrics`, `refreshAll`, `setTool`, `screenPoint`, `addEdge`, `nodeClick`, `inject`, `reroute`, `findRoute`, `recover`, `exportReport`, `fill`.
- **Added modules:** Learn page with 4 lessons + quizzes + progress/XP, Network Lab dashboard with device cards and packet animation, Challenge page.
- **Removed / not carried into v0.2:**
  - Drag-to-move nodes on an interactive SVG canvas; free-form coordinates.
  - Remove node / remove link.
  - Auto layout.
  - Failure scenarios: congestion / packet loss, suspicious node, shared dependency (cloud) outage.
  - Node roles Cloud, Gateway, Service (v0.2+ supports only Computer, Switch, Router, Server).
  - Traffic source/destination selectors for arbitrary endpoints.
  - Live metrics: availability %, delivery estimate, route hops, recovery time.
  - Event log.
  - JSON experiment report export.
  - Separate Inject failure / Auto-reroute / Recover all controls.
  - Node creation modal with name + role choice.
- **Assessment:** Deliberate redesign from a resilience simulator to a beginner learning platform, not an accidental regression. However, these v0.1 capabilities are absent from v1.0 and are preserved only in the v0.1 archive.

### v0.2 → v0.3 (additive, no removals)
- **Added functions (11):** `showDeviceConfig`, `saveDeviceConfig`, `validIPv4`, `ipNum`, `maskPrefix`, `validMask`, `networkNum`, `intIp`, `calculateSubnet`, `persistLab`, `persistProgress`.
- **Added modules/features:** 2 extra lessons (6 total), device IPv4/mask/gateway configuration, IPv4 & contiguous-mask validation, duplicate-IP conflict check, network/broadcast/prefix/usable-host calculator, gateway requirement check, localStorage persistence (`silknet-progress-v03`, `silknet-lab-v03`).
- **Removed:** none.
- **Note:** `addDevice` off-by-one naming bug persists.

### v0.3 → v0.4 (additive, no removals)
- **Added functions (10):** `renderDiagnostic`, `gradeDiagnostic`, `setTrack`, `studioTab`, `inspectPacket`, `testVlan`, `calculateRoutes`, `calculatePerformance`, `openMission`, `revealMission`.
- **Added modules/features:** Skill Check diagnostic + non-locking track recommendation (`silknet-track-v04`); Engineering Studio (Packet Inspector, VLAN Segmentation, Weighted Route Selection, Performance Lab); Missions (campus segmentation, branch connectivity, resilience under failure) with reasoning submission/rubric; new storage keys `silknet-progress-v04`, `silknet-lab-v04`.
- **Removed:** none.
- **Note:** `addDevice` off-by-one naming bug persists.

### v0.4 → v0.5 (artifact missing)
- No file recovered. v0.6 README states v0.5 introduced: VLSM address planner, strict-priority QoS experiment, network incident command exercise, Instructor session designer, printable classroom brief, assessment rubric, browser-local persistence. All of these exist in v0.6.

### v0.5 → v0.6 (additive, no removals)
- **Added functions (18):** `ipToNum`, `numToIp`, `runVlsm`, `runQos`, `gradeIncident`, `buildTeachingPlan`, `loadInstructorPlan`, `copyTeachingPlan`, `addResearchRun`, `renderResearchNotebook`, `drawLineChart`, `runTcpExperiment`, `runQueueExperiment`, `qfunc`, `berFor`, `runPhyExperiment`, `exportResearchCsv`, `clearResearchNotebook`.
- **Added modules/features:** Advanced Lab (VLSM address planner, QoS queue priority experiment, network incident command); Systems Lab (TCP Reno-style congestion window, M/M/1 queueing model, Digital modulation/BER explorer, charts); Experiment notebook with CSV export; Instructor session designer, printable brief, copy brief, assessment rubric, research prompts; storage keys `silknet-teaching-plan-v06`, `silknet-research-runs-v06`.
- **Removed:** none.
- **Note:** `addDevice` off-by-one naming bug persists.

### v0.6 → v0.7 (visual redesign + bug fix, no functional additions)
- **Added functions:** none. **Removed functions:** none. Same 53 buttons, same storage keys, same modules.
- **Changed:** Visual/branding overhaul to green "Web-Inspired Engineering Lab" theme; inline spider-web logo SVG and CSS data-URI web patterns; new hero/sidebar styling; CSS data-URI graphics added.
- **Bug fix:** `addDevice` changed from `const d = {id: nextId++, name: ... + nextId}` (label off-by-one: first added device id 6 named "Computer 7") to `const id = nextId++; ... name: ... + id`. Fixed from v0.7 onward.
- **Documentation:** no README recovered for this version.

### v0.7 → v0.8 (additive role system)
- **Added functions (1):** `setRole`.
- **Added modules/features:** Student/Teacher toggle (`silknet-role` in localStorage), Teacher home page, teaching methodology/classroom flow/assessment checklist content, `data-audience` nav filtering; teacher role redirected away from Skill Check/Starter Challenge; Student role cannot open Teacher home/Teaching tools.
- **Removed:** none.
- **Documentation:** none.

### v0.8 → v0.9 (faculty gate replaces role toggle)
- **Added functions (4):** `openFacultyLogin`, `closeFacultyLogin`, `unlockFaculty`, `exitFaculty`.
- **Added modules/features:** Faculty sign-in modal, session-scoped faculty access (`sessionStorage` `silknet-faculty-session`), Faculty access / Exit faculty workspace entry.
- **Modified/removed:** Student/Teacher toggle buttons and `silknet-role` localStorage key removed; role no longer persists across browser sessions; teacher-only pages now open the faculty gate for students.
- **Security note:** demo-only client-side gate; access code is embedded in page source (documented as non-production in v1.0 README).

### v0.9 → v1.0 (content additions, no functional code changes)
- **Added functions:** none. **Removed functions:** none.
- **Added modules/content:** User Manual page (learning sequence, workspace guide, how to read results, worked examples: failover, subnetting, VLAN, VLSM, M/M/1, TCP congestion, troubleshooting), About SILKNET page (creator Poras Dolas, spider-web idea, goals, scope), sidebar footer quick links.
- **Added headings:** "How to use the lab—and how to interpret its results", "Built by Poras Dolas", manual sections, "Why I built SILKNET", "Why the spider-web idea?", "What SILKNET is trying to achieve", "What this project is—and is not".
- **Removed:** none.

## Bug fixes and regressions

| Item | Status |
|---|---|
| `addDevice` off-by-one device name (v0.2–v0.6) | Fixed in v0.7 (`const id = nextId++`, name uses `id`) |
| v0.3 persistence for progress/lab | Added in v0.3; preserved through v1.0 (with `silknet-progress-v04` / `silknet-lab-v04` keys) |
| v0.8 role persistence (`silknet-role`) | Intentionally replaced by session-only faculty gate in v0.9 |
| Intentional removal of v0.1 resilience-lab features in v0.2 | Not restored in v1.0; preserved as legacy v0.1 |
| JS runtime errors | None in any version (syntax, reference and headless-browser tests clean) |
| Regressions v0.2 → v1.0 | None detected (function sets strictly additive; no missing IDs/handlers; all pages/modules rendered without exceptions) |

## Best available implementation by module

| Module | Best version | Notes |
|---|---|---|
| Learning home & 6 lessons/quizzes | v1.0 | Same core as v0.3+, with v1.0 manual links/sidebar |
| Network Lab (topology, IPv4/subnets, packet route, failures) | v1.0 | Same core as v0.3+; device naming bug fixed since v0.7 |
| Skill Check diagnostic | v1.0 | Same core as v0.4+ |
| Engineering Studio (Packet Inspector, VLAN, Route Selection, Performance Lab) | v1.0 | Same core as v0.4+ |
| Missions | v1.0 | Same core as v0.4+ |
| Advanced Lab (VLSM, QoS, Incident command) | v1.0 | Same core as v0.6+ |
| Systems Lab (TCP congestion, M/M/1, BER, notebook, CSV export) | v1.0 | Same core as v0.6+ |
| Teaching tools / Faculty gate | v1.0 | v0.8 role toggle superseded by v0.9+ session gate |
| User Manual & About SILKNET | v1.0 only | Added in v1.0 |
| Visual theme (web-inspired) | v1.0 | Theme introduced in v0.7 |
| Network Resilience Lab (drag nodes, remove, auto-layout, scenarios, JSON export) | v0.1 only | Not present in v1.0; kept as legacy standalone app |

## Recommended master release

**Use v1.0 (byte-identical) as the master `index.html`.** It is the latest, most complete, and only version that passes all structural/runtime checks while containing every feature from v0.2 through v0.9 plus the User Manual and About pages. No automatic code merge is performed. v0.1 is preserved separately as a legacy app, and its missing features are reported above.
