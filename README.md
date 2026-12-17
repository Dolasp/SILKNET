<h1 align="center">SILKNET</h1>

<p align="center">
  <strong>Build. Break. Measure. Explain.</strong><br>
  An independent, browser-based engineering learning platform for exploring network connectivity, failure, resilience and recovery.
</p>

<p align="center">
  <img alt="Version 1.0" src="https://img.shields.io/badge/version-1.0-2ea44f?style=flat-square&labelColor=0d2816">
  <img alt="Stack: HTML, CSS and JavaScript" src="https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JS-2ea44f?style=flat-square&labelColor=0d2816">
  <img alt="Dependencies: none" src="https://img.shields.io/badge/dependencies-0-2ea44f?style=flat-square&labelColor=0d2816">
  <img alt="Build step: none" src="https://img.shields.io/badge/build-none-2ea44f?style=flat-square&labelColor=0d2816">
  <img alt="Documentation: in-app manual and worked examples" src="https://img.shields.io/badge/docs-manual%20%2B%20examples-2ea44f?style=flat-square&labelColor=0d2816">
  <img alt="Status: educational prototype" src="https://img.shields.io/badge/status-educational%20prototype-c98a1a?style=flat-square&labelColor=0d2816">
</p>

<p align="center">
  <img src="assets/screenshots/v0.9-01-learning-home.png" alt="SILKNET Learning Home with the dark green interface, sidebar navigation, lesson progress and a starter concept card" width="100%">
</p>
<p align="center">
  <sub><strong>Learning Home</strong> — screenshot from v0.9; v1.0 retains the workspace and adds the User Manual and About SILKNET pages.</sub>
</p>

**SILKNET v1.0** is a self-contained, browser-based engineering learning platform created by Poras Dolas. It turns networking and systems concepts into visual, interactive experiments built around a spider-web-inspired idea: connected elements depend on one another, a failure can propagate, and alternate paths can preserve a service. The repository contains the v1.0 master application, its in-app User Manual, and a recovered archive of earlier releases.

## Contents

- [The Concept](#the-concept)
- [Why SILKNET Exists](#why-silknet-exists)
- [Features](#features)
- [Screenshots](#screenshots)
- [How to Run](#how-to-run)
- [Technical Overview](#technical-overview)
- [Learning Examples](#learning-examples)
- [Project Limitations](#project-limitations)
- [Development History](#development-history)
- [Creator](#creator)
- [Documentation and Navigation](#documentation-and-navigation)

---

## The Concept

SILKNET explores a network as a connected structure whose parts depend on each other. The spider-web motif gives that idea a visual language and a practical learning loop:

- **Connectivity.** Devices and links form paths through a topology. In Network Lab, a Computer reaches a Server across Switches, Routers and a Backup router.
- **Dependencies.** A packet's journey depends on more than its endpoints: it relies on intermediate devices, working links, valid addressing and, where needed, a gateway.
- **Failure propagation.** Failing a link or taking a device offline removes paths from the topology and can interrupt the service that depended on them.
- **Resilience.** Redundancy adds alternate paths. After a failure, re-sending the packet tests whether a remaining route keeps the service reachable.
- **Recovery and rerouting.** The route finder searches the remaining connected graph and reports the new path and hop count, making recovery visible rather than assumed.

> **A metaphor, not a biological claim.** The spider web is an inspiration for the visual identity and learning model. SILKNET does not claim that computer networks behave like biological spider webs; its green web-inspired theme is a design language, not a scientific finding.

## Why SILKNET Exists

Networking is often taught through definitions, diagrams and equations. Those foundations matter, but they can be difficult to connect to system behaviour: what a packet path actually means, why a link failure matters, how congestion builds, or why redundancy alone does not guarantee service.

SILKNET was created to make those connections visible and testable. Its modules ask learners to move from a concrete experiment to an engineering explanation instead of only reading a result:

- **Predict first.** Commit to what should happen before running an experiment.
- **Test and observe.** Send a packet, fail a link, change a parameter and inspect the route, trace, chart or calculation.
- **Explain and defend.** Answer a quick check, interpret a model, or write an engineering rationale with its assumptions and limitations.

It is designed for students, engineering educators and curious learners. Faculty tools help structure demonstrations and classroom discussion; they do not manage classes or collect student work. SILKNET is meant to complement a networking lab, not replace one.

## Features

SILKNET organizes its content into focused workspaces within a single page. The v1.0 master application contains all of the following modules.

### Student Workspace

- **Learning Home** presents six short beginner lessons in order: *What is a computer network?*, *Meet the network devices*, *Topology: how devices connect*, *Packets: data in motion*, *IPv4 addresses*, and *Subnet masks and gateways*.
- Each lesson combines a concept explanation, a small task or lab prompt, a quick check and a completion control. Learning Home tracks completed lessons and learning points in the browser.
- Lessons connect directly to practice; for example, the first concept prompt asks learners to send a packet from a computer to a server in the Network Lab.
- The v1.0 sidebar adds quick links to the **User Manual** and **About SILKNET** pages.
- No account or sign-in is required. Student progress is stored locally in the current browser.

### Network Lab

- **Starter topology** containing a Computer, Switch, Router, Backup router and Server, with controls to reset the example.
- **Topology building:** add up to 12 devices (Computer, Switch, Router or Server), connect two devices, toggle the selected device online or offline, and select a link to fail or restore it.
- **IPv4 configuration:** assign an IPv4 address, subnet mask and default gateway; validate IPv4 addresses and contiguous masks; detect duplicate IP assignments; and save device settings.
- **Subnet calculator:** enter an IPv4 address and mask to obtain the network address with prefix, broadcast address, usable host count and mask.
- **Packet journeys:** send a packet from the online Computer to the online Server through online devices and active links. The lab uses a breadth-first graph search to report the route and hop count, and checks addressing and gateway requirements when the endpoints are in different subnets.
- **Failure experiments:** fail a link or take a device offline, then send the packet again to observe whether a backup path keeps the service reachable. Restore links to reset the failure state.
- Lab state and progress persist in the browser between reloads.

### Engineering Studio

Four focused tabs turn networking concepts into inspectable examples:

- **Packet Inspector** — three illustrative encapsulation scenarios (a TCP web request, UDP voice and DNS) showing how protocol layers are described. These are teaching illustrations, not captured packets.
- **VLAN Segmentation** — assign Endpoint A and Endpoint B to VLANs, then check Layer-2 reachability. Endpoints in the same VLAN share a broadcast domain in the model; different VLANs require a Layer-3 function for inter-VLAN communication.
- **Route Selection** — compare candidate paths using configurable link costs and see how total path cost determines the selected route.
- **Performance Lab** — enter bandwidth (Mbps), one-way latency (ms), packet loss (%) and payload size (bytes) to estimate serialization delay, latency and loss-adjusted link performance.

### Advanced Lab

- **VLSM / IP planning** — allocate subnets from a parent network using largest-first, power-of-two blocks based on host requirements, and review the resulting allocation.
- **QoS / queueing** — explore how strict-priority scheduling behaves on a congested outbound link.
- **Incident response** — work through a structured network incident exercise that asks for analysis and justified engineering decisions.
- **Design trade-offs** — the exercises emphasize assumptions and explainable decisions rather than single-number answers.

### Systems Lab

Analytical teaching models with visible inputs, outputs and assumptions:

- **TCP congestion window** — a Reno-style teaching model showing slow start, congestion avoidance and multiplicative decrease after a loss event. Inputs include initial cwnd, initial ssthresh, number of RTT rounds and the loss round; the lab plots the congestion window and produces a round-by-round trace.
- **M/M/1 queueing model** — enter arrival rate λ (packets/s) and service rate μ (packets/s) to calculate utilization, mean time in system W, mean queue wait Wq, and system and queue lengths L and Lq. The lab reports when the steady-state model is not valid (λ ≥ μ).
- **Digital modulation / BER explorer** — compare BPSK, QPSK, 16-QAM and 64-QAM using theoretical uncoded AWGN bit-error approximations and spectral efficiency.
- **Experiment notebook** — record runs from the analytical experiments in a local notebook, export the notebook as CSV, and clear it.

### Missions and Challenges

- **Skill Check** — a five-question diagnostic that recommends a Foundation, Engineering or Advanced systems starting track. All tracks remain accessible; the recommendation is guidance, not a lock.
- **Starter Challenge: Keep the computer connected** — build a second path so a small computer lab can still reach its central server after one link fails. The challenge states success criteria (at least two possible routes, delivery after a failure, and an explanation of why the backup route works) and closes with a knowledge check.
- **Mission Control** — three scenario-based engineering missions: *Campus segmentation*, *Branch connectivity*, and *Resilience under failure*. Each mission presents a situation, asks the learner to submit an engineering decision and rationale, and provides review guidance and a rubric.

### Faculty Workspace and Teaching Tools

- **Session-scoped faculty access** — the Faculty access dialog unlocks the teaching workspace for the current browser session. The unlock is kept in `sessionStorage` and can be exited.
- **Teacher Home** — outlines a teaching approach, a suggested 60-minute classroom flow and an assessment checklist.
- **Instructor session designer** — specify a session title, target cohort, duration, experiment focus and learning outcome. Generate a classroom brief from those inputs, copy the brief, or print / save it as PDF.
- **Assessment rubric** — a suggested 100-mark rubric with five criteria: technical correctness (30), evidence and testing (25), reasoning and trade-offs (25), communication / diagram (10), and limitations / assumptions (10).
- The teaching workspace creates a local brief and rubric only. It does not create classes, publish assignments, collect student submissions or store grades.

> **Demo gate notice:** Faculty access is a client-side demonstration gate. The access code is visible in the page source, so it is not authentication or authorization. Do not use it to protect confidential student or institutional information.

### User Manual and About Pages

- **User Manual** *(new in v1.0)* — an in-app field guide covering the recommended learning sequence, what each workspace is for, how to read a simulation result, six worked examples, a troubleshooting checklist and model limitations.
- **About SILKNET** *(new in v1.0)* — the creator's story and motivation, the spider-web inspiration, project goals, and a clear statement of what SILKNET is and is not.
- Both pages are embedded in `index.html` and linked from the sidebar; no separate manual file is required.

## Screenshots

Eleven recovered screenshots are included in [`assets/screenshots/`](assets/screenshots/). Screenshots 1–9 capture v0.9; screenshots 10–11 capture the v1.0 User Manual and About pages. The hero image above shows Learning Home (v0.9); the gallery below shows the other ten views.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v0.9-02-network-lab.png" alt="SILKNET Network Lab showing the topology, device controls, packet journey panel and subnet calculator" width="400">
      <br><sub><strong>Network Lab</strong> — starter topology, packet journey, device configuration, subnet tools and failure controls.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v0.9-03-engineering-studio.png" alt="SILKNET Engineering Studio showing the Packet Inspector tab" width="400">
      <br><sub><strong>Engineering Studio</strong> — Packet Inspector tab shown; VLAN Segmentation, Route Selection and Performance Lab are separate tabs.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v0.9-04-missions.png" alt="SILKNET Mission Control showing scenario-based engineering missions" width="400">
      <br><sub><strong>Mission Control</strong> — scenario-based engineering missions with decision prompts and rationale review.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v0.9-05-advanced-lab.png" alt="SILKNET Advanced Network Engineering Lab showing VLSM, QoS and incident-response exercises" width="400">
      <br><sub><strong>Advanced Lab</strong> — VLSM planning, QoS priority and incident-response exercises.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v0.9-06-systems-lab.png" alt="SILKNET Advanced Systems and Research Lab showing analytical experiment tools" width="400">
      <br><sub><strong>Systems Lab</strong> — analytical models for congestion control, queueing, modulation and experiment export.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v0.9-07-skill-check.png" alt="SILKNET Skill Check diagnostic" width="400">
      <br><sub><strong>Skill Check</strong> — five-question diagnostic suggesting a non-locking starting track.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v0.9-08-starter-challenge.png" alt="SILKNET Starter Challenge, Keep the computer connected" width="400">
      <br><sub><strong>Starter Challenge</strong> — “Keep the computer connected” redundancy challenge and knowledge check.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v0.9-09-faculty-sign-in.png" alt="SILKNET faculty sign-in dialog" width="400">
      <br><sub><strong>Faculty sign in</strong> — session-scoped demo gate for the teaching tools; not secure authentication.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v1.0-10-user-manual.png" alt="SILKNET v1.0 User Manual page" width="400">
      <br><sub><strong>User Manual</strong> — in-app field guide with a recommended sequence, worked examples and troubleshooting.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/v1.0-11-about-silknet.png" alt="SILKNET v1.0 About SILKNET page" width="400">
      <br><sub><strong>About SILKNET</strong> — creator story, motivation and project scope.</sub>
    </td>
  </tr>
</table>

File details, dimensions, hashes and capture provenance for every image are in [`assets/screenshots/MANIFEST.json`](assets/screenshots/MANIFEST.json) and [`docs/ASSET_INVENTORY.md`](docs/ASSET_INVENTORY.md). No screenshots survive for v0.1–v0.8.

## How to Run

### Open locally

SILKNET has no build step, package manager, server, account or environment configuration.

1. Clone the repository:

   ```bash
   git clone https://github.com/Dolasp/SILKNET.git
   ```

2. Open `index.html` in a modern desktop browser. The root file is the complete v1.0 master application.
3. Start with **Learning Home** and the sidebar, then open **User Manual** for the guided sequence and worked examples.
4. To inspect an earlier release, open `index.html` inside its folder in `versions/`; each archived version is self-contained.
5. App state is stored in browser storage for the current browser and origin. Clearing site data, using private browsing or switching browser or device starts fresh, and storage behaviour on `file://` can vary by browser.

### Publish with GitHub Pages

The repository is ready to serve as a static site from branch `main`, repository root. No CI workflow or build command is required.

1. In the GitHub repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/** (root), then save.
4. After GitHub publishes the site, the project URL is `https://dolasp.github.io/SILKNET/`. Archived applications are available under `versions/` on the same site.

The root `.nojekyll` file disables Jekyll processing so that `versions/_archives/` is served unchanged. Publishing is not enabled by the repository files alone; it must be configured in repository settings. The faculty gate is a client-side demo and is not suitable for protecting confidential information on a public site.

## Technical Overview

SILKNET v1.0 is a static single-page application with no backend, telemetry or network synchronisation. The entire application lives in the root `index.html`.

```mermaid
flowchart LR
    APP["index.html<br/>HTML + inline CSS + JavaScript"]
    WS["Student workspace<br/>lessons and progress"]
    LAB["Network Lab<br/>graph path search + IPv4 checks"]
    STUDIO["Engineering Studio<br/>rule checks + performance formulas"]
    ADV["Advanced Lab<br/>VLSM / QoS / incident response"]
    SYS["Systems Lab<br/>TCP / M/M/1 / BER models"]
    FAC["Teaching tools<br/>session design + rubric"]
    STORE["Browser storage<br/>localStorage / sessionStorage"]

    APP --> WS
    APP --> LAB
    APP --> STUDIO
    APP --> ADV
    APP --> SYS
    APP --> FAC
    WS --> STORE
    LAB --> STORE
    SYS --> STORE
    FAC --> STORE
```

| Aspect | Implementation in v1.0 |
|---|---|
| **Packaging** | Single self-contained `index.html`: 263 lines and 120,935 bytes at release. |
| **Markup and styling** | Inline CSS and HTML with a dark green web-inspired visual system; inline SVG for the logo, topology and charts; CSS web-pattern backgrounds. |
| **Application logic** | Inline vanilla JavaScript; no frameworks, third-party libraries, bundlers or package files. |
| **Network model** | A graph of devices and links with breadth-first path search (`pathFind`) for the Network Lab. IPv4, subnet-mask and gateway logic are simplified teaching rules. |
| **Analytical models** | Rule checks, weighted path comparison, arithmetic estimates, VLSM allocation, strict-priority QoS, a Reno-style TCP congestion model, M/M/1 equations and uncoded AWGN BER approximations. |
| **External requests** | None from the application: no `fetch`, `XMLHttpRequest`, WebSocket or external scripts, fonts, stylesheets or images. |
| **Browser support** | Intended for modern desktop browsers; responsive breakpoints adjust the layout for narrower windows. |
| **Architecture** | One page with a sidebar and workspace panels shown in place; there is no router, API, database or user account system. |

### Browser storage

| State | Storage | Key and notes |
|---|---|---|
| Learning progress | `localStorage` | `silknet-progress-v04`, with read fallback to `silknet-progress-v03` |
| Network Lab topology and settings | `localStorage` | `silknet-lab-v04`, with read fallback to `silknet-lab-v03` |
| Skill Check starting track | `localStorage` | `silknet-track-v04` |
| Systems Lab experiment notebook | `localStorage` | `silknet-research-runs-v06` |
| Teaching session plan | `localStorage` | `silknet-teaching-plan-v06` |
| Faculty workspace unlock | `sessionStorage` | `silknet-faculty-session`; cleared when the browser session ends or the workspace is exited |

Storage is local to the browser and origin. Nothing is uploaded, synchronised or backed up by SILKNET.

## Learning Examples

The in-app **User Manual** contains six worked examples. The values and expected observations are summarized here; open `index.html` → **User manual** for the click-by-click walkthrough.

**1. Network Lab — observe a backup route**

In the starter topology (Computer, Switch, Router, Backup router, Server), click **Send packet** and note the route and hop count. Select the link between **Switch** and **Router**, choose **Fail selected link**, and send the packet again. If the alternate path is available, the route should use the **Backup router**. Choose **Restore all links** to reset the failure state.

*Model boundary:* this is graph-based path selection over the remaining connected topology, not a real routing protocol such as OSPF or BGP.

**2. Network Lab — calculate a subnet**

Enter IPv4 address `192.168.1.10` and subnet mask `255.255.255.0`, then choose **Calculate network**.

- Network address: `192.168.1.0/24`
- Broadcast address: `192.168.1.255`
- Usable host addresses: `254`

A /24 contains 256 total addresses; in an ordinary subnet the network and broadcast addresses cannot be assigned to hosts, leaving 254 usable addresses.

**3. Engineering Studio — understand VLAN separation**

Open **VLAN Segmentation**. Set Endpoint A to VLAN 10 and Endpoint B to VLAN 10, then run the check. Change Endpoint B to VLAN 20 and run it again. Same-VLAN endpoints share a Layer-2 broadcast domain under the model's assumptions; different VLANs require a Layer-3 function for inter-VLAN communication.

*Model boundary:* this is a rule-based teaching check, not a configured managed switch.

**4. Advanced Lab — fit departments into an address block with VLSM**

In the VLSM planner, use parent network `10.20.0.0/24` with host requirements Engineering `100`, Administration `50`, Guest `25` and Servers `10`, then choose **Allocate address plan**. The planner sorts requests largest-first and allocates power-of-two blocks: `/25`, `/26`, `/27` and `/28` respectively, with 16 addresses left over in this example.

*Model boundary:* the planner is an educational allocator. It does not account for gateway reservations, future growth, special prefixes or operational policy.

**5. Systems Lab — see congestion build up with M/M/1**

Use arrival rate λ = `75` packets/s and service rate μ = `100` packets/s. Under the M/M/1 assumptions, utilization ρ = λ / μ = `0.75` (75%), mean time in system W = 1 / (μ − λ) = `0.04 s` (40 ms), and mean queue wait Wq = λ / [μ(μ − λ)] = `0.03 s` (30 ms). As λ approaches μ, delay rises sharply; if λ ≥ μ, the steady-state M/M/1 solution is not finite.

*Model boundary:* an analytical single-server model with Poisson arrivals, exponential service times and infinite queue capacity — not a packet-by-packet router simulation.

**6. Systems Lab — inspect TCP congestion-window growth**

In the TCP congestion-window model, use initial cwnd = `1` MSS, initial ssthresh = `16` MSS, `20` RTT rounds and a loss at round `12`, then run the experiment. Read the plotted congestion window and the round-by-round trace, locate the loss round, and compare growth before and after the timeout response.

*Model boundary:* the model demonstrates slow start, congestion avoidance and a simplified timeout response. It is not a complete TCP Reno implementation and does not model fast retransmit, SACK, CUBIC or BBR.

## Project Limitations

SILKNET is an educational prototype, not a network emulator or production network-management system.

**Simulation and scope**

- SILKNET does not configure your computer, send packets over a real network, capture live traffic, manage devices or emulate a complete TCP/IP stack. The visual network and engineering exercises are deliberately simplified.
- Network Lab uses breadth-first graph connectivity over conceptual devices and links. It does not implement Ethernet switching, ARP, router interfaces, routing tables, routing-protocol convergence, ICMP, TCP/UDP transport or packet capture.
- Route Selection is a weighted-cost comparison; VLAN Segmentation is a rule check; Performance Lab is arithmetic; Packet Inspector shows illustrative headers rather than captured packets.
- VLSM allocation is illustrative and excludes gateway reservations, growth margins, special-use prefixes and organisational policy. QoS is a strict-priority teaching model, and the incident exercise is guided reasoning rather than an operational playbook.

**Analytical models**

- The TCP congestion-window experiment is a Reno-style teaching approximation with a simplified timeout response; it is not a full TCP implementation.
- The M/M/1 model is a steady-state analytical model requiring Poisson arrivals, exponential service, one server and λ < μ; it is not a discrete-event simulation of a real router.
- The modulation / BER explorer uses uncoded theoretical AWGN approximations. It does not model channel coding, fading, synchronisation errors or hardware impairments, and its values are not RF measurements.

**Data, access and classroom use**

- There are no accounts, server-side storage, shared classrooms, assignment publishing, student submissions or backups. Progress, lab state, experiment runs and teaching plans remain in the current browser.
- Clearing browser data or switching browser or device may lose access to saved state.
- Faculty access is a client-side demonstration gate whose code is in the page source. It is not secure authentication and must not be used to protect confidential information.
- The assessment rubric is a suggested starting point; faculty must adapt it to course outcomes and institutional policy.

For implementation, measurement or research work, check these concepts against textbooks, standards, Wireshark, Mininet, ns-3, Linux traffic control, SDRs or physical networking equipment. Do not treat SILKNET's outputs as production network designs, operational diagnoses or validated research findings.

## Development History

SILKNET was developed and packaged on **2026-12-17** (IST). Ten versions were identified, v0.1–v1.0, and nine were recovered. Every recovered application file and original archive is preserved unchanged under `versions/`; the master v1.0 file is at the repository root. v1.0 is the final and most complete version, retaining the modules introduced in earlier releases.

| Version | Title | What it introduced or changed | Application | Docs and original archive |
|---|---|---|---|---|
| v0.1 | Network Resilience Lab | First standalone resilience simulator: draggable SVG topology, node/link removal, auto-layout, scenario injection, live metrics, event log and JSON report export. | [Open app](versions/v0.1-network-resilience-lab/index.html) | [README](versions/v0.1-network-resilience-lab/README.md) · [ZIP](versions/_archives/SILKNET_MVP_0.1.zip) |
| v0.2 | Networking Foundations | Complete redesign into a learning platform: sidebar, guided lessons with quick checks, Network Lab packet journeys, backup-route example and starter challenge. | [Open app](versions/v0.2-networking-foundations/index.html) | [README](versions/v0.2-networking-foundations/README.md) · [ZIP](versions/_archives/SILKNET_v0.2_Networking_Foundations.zip) |
| v0.3 | Integrated Networking Foundations Lab | IPv4 address, mask and gateway configuration; subnet calculator and validation; two more lessons (six total); browser persistence. | [Open app](versions/v0.3-integrated-networking-lab/index.html) | [README](versions/v0.3-integrated-networking-lab/README.md) · [ZIP](versions/_archives/SILKNET_v0.3_Integrated_Networking_Lab.zip) |
| v0.4 | Adaptive Network Engineering Lab | Skill Check; Engineering Studio with Packet Inspector, VLAN Segmentation, Route Selection and Performance Lab; scenario Missions. | [Open app](versions/v0.4-adaptive-network-engineering-lab/index.html) | [README](versions/v0.4-adaptive-network-engineering-lab/README.md) · [ZIP](versions/_archives/SILKNET_v0.4_Adaptive_Network_Engineering_Lab.zip) |
| v0.5 | Not recovered | No ZIP, HTML or README was found. Features attributed to v0.5 in the v0.6 README appear in v0.6 and later. | — | — |
| v0.6 | Advanced Systems & Research Lab | Advanced Lab (VLSM planner, strict-priority QoS, incident command); Systems Lab (TCP congestion, M/M/1, modulation/BER, CSV notebook); teaching tools (session designer, printable brief, rubric). | [Open app](versions/v0.6-advanced-systems-research-lab/index.html) | [README](versions/v0.6-advanced-systems-research-lab/README.md) · [ZIP](versions/_archives/SILKNET_v0.6_Advanced_Systems_Research_Lab.zip) |
| v0.7 | Web-Inspired Engineering Lab | Green web-inspired visual rebrand with spider-web logo and patterns; fixes the `addDevice` off-by-one device-name bug present in v0.2–v0.6. | [Open app](versions/v0.7-web-inspired-engineering-lab/index.html) | No original README or ZIP saved |
| v0.8 | Engineering Learning Platform | Adds student/teacher roles, Teacher Home and role-aware navigation. | [Open app](versions/v0.8-engineering-learning-platform/index.html) | No original README or ZIP saved |
| v0.9 | Engineering Learning Platform | Replaces the role toggle with a session-scoped faculty sign-in gate around the teaching tools. | [Open app](versions/v0.9-engineering-learning-platform/index.html) | No original README or ZIP saved |
| v1.0 | Engineering Learning Platform | Adds the User Manual and About SILKNET pages, worked examples, troubleshooting and sidebar quick links; preserves all modules. | [Open `index.html`](index.html) | [ZIP](versions/_archives/SILKNET_v1.0_User_Manual_About_Creator.zip) · this README |

> **Recovery gap: v0.5 is missing.** No v0.5 archive, HTML file or README survives in the recovered sources. The v0.6 README credits v0.5 with the VLSM address planner, strict-priority QoS experiment, network incident command exercise, instructor session designer, printable classroom brief, assessment rubric and browser-local persistence; all of those features are present from v0.6 onward, so no feature loss is evident. Further evidence is recorded in [`docs/VERSION_HISTORY.md`](docs/VERSION_HISTORY.md) and [`docs/RECOVERY_REPORT.md`](docs/RECOVERY_REPORT.md).

> **v0.1 legacy note.** v0.1 was a different application with draggable nodes, node/link removal, auto-layout, congestion and outage scenarios, live metrics, an event log and JSON export. The v0.2 redesign intentionally dropped those features; they were not merged into v1.0 and remain available only in the v0.1 application and ZIP.

The v0.2 release was previously pushed to this repository as a single commit. The restored history keeps that commit as an ancestor of v1.0 and preserves the original v0.2 files in `versions/v0.2-networking-foundations/`.

## Creator

**Built by Poras Dolas**  
Computer Science & Design engineering student  
Independent engineering-learning project

SILKNET began with a simple question: *what if networking could be learned the way engineers actually work — by building a system, stressing it, watching where it fails and understanding how it recovers?*

| Goal | How SILKNET approaches it |
|---|---|
| **Learn by doing** | Turns networking concepts into visible, repeatable experiments. |
| **Think like an engineer** | Asks learners to predict, test, measure, explain and defend decisions. |
| **Make teaching practical** | Gives faculty a way to structure demonstrations and classroom discussions. |
| **Respect technical truth** | Shows assumptions and limitations rather than presenting teaching models as real networks. |

A spider web is a connected structure: a disturbance at one point can affect the wider structure, while alternate connections can sometimes preserve continuity. That became SILKNET's central metaphor for connections, dependencies, failure, resilience and recovery. The web is an inspiration for learning about network resilience, not a claim that computer networks behave exactly like biological webs.

SILKNET is an independent educational prototype intended for students, engineering educators and curious learners who want to explore networking concepts more actively. It is not a commercial network-management product, a replacement for a networking lab, or a validated research simulator. Its models should be checked against textbooks, standards, packet-analysis tools and real testbeds before being used for operational or research conclusions.

> *Build · Break · Measure · Explain*  
> — Poras Dolas, Creator of SILKNET

The same introduction is available in the application's **About SILKNET** page.

## Documentation and Navigation

The repository layout is:

```text
.
├── index.html                  # v1.0 master application (self-contained)
├── README.md                   # repository overview (this document)
├── .nojekyll                   # GitHub Pages: bypass Jekyll processing
├── docs/
│   ├── RECOVERY_REPORT.md
│   ├── VERSION_HISTORY.md
│   ├── COMPARISON_REPORT.md
│   └── ASSET_INVENTORY.md
├── assets/
│   └── screenshots/            # 11 recovered PNGs + MANIFEST.json
└── versions/
    ├── README.md               # archive index and provenance
    ├── v0.1-network-resilience-lab/
    ├── ...                     # one folder per recovered version
    └── _archives/              # 6 original ZIP archives
```

| Resource | What it contains |
|---|---|
| [Master application](index.html) | The complete v1.0 application; open it in a browser to use every workspace, including the in-app User Manual and About SILKNET pages. |
| [Recovery report](docs/RECOVERY_REPORT.md) | Recovery method, findings, missing artifacts, hash checks and release notes. |
| [Version history](docs/VERSION_HISTORY.md) | Per-version feature, UI and documentation notes from v0.1 through v1.0. |
| [Comparison report](docs/COMPARISON_REPORT.md) | Function and DOM growth, version diffs, bug fixes and best-version-by-module comparison. |
| [Asset inventory](docs/ASSET_INVENTORY.md) | Screenshot and documentation inventory, embedded graphics, hashes and duplicate analysis. |
| [Version archive index](versions/README.md) | All recovered versions, their original archives and provenance. |
| [Original ZIP archives](versions/_archives/) | The six original release ZIP files: v0.1, v0.2, v0.3, v0.4, v0.6 and v1.0. |
| [Screenshot manifest](assets/screenshots/MANIFEST.json) | Dimensions, byte sizes, SHA-256 hashes and capture provenance for each screenshot. |
| [Screenshots folder](assets/screenshots/) | The 11 recovered PNG screenshots used in this README and the asset inventory. |
| [Recovered release folders](versions/) | v0.1–v0.4 and v0.6–v0.9, each with its own `index.html`; no v0.5 artifact exists. |

The master application and recovered historical artifacts are preserved byte-for-byte. This README, the archive index and the four reports in `docs/` were prepared during recovery. No open-source license is declared in this repository.
