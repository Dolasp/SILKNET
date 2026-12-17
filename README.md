# SILKNET v0.2 — Networking Foundations

A beginner-focused, browser-based educational networking prototype for engineering students.

## Run locally
Open `index.html` in a modern browser. No installation, backend, API key, or build step is required.

## Included
- Learn section with four guided beginner lessons and knowledge checks
- Network Lab with sample topology (computer, switch, router, server, backup router)
- Add devices and connect them by selecting two nodes
- Simulate packet delivery using a breadth-first path search
- Fail and restore links; toggle device availability
- Packet path animation and hop count
- Beginner challenge explaining redundancy and fault tolerance
- Responsive dark dashboard UI

## Educational limitations
This is a graph-based teaching model, not a full network simulator. It does not implement Ethernet frames, real IP addressing, ARP, TCP/UDP, routing protocols, queues, real latency, or real packet transmission. Packet animation and hop count are illustrative. The next technical milestone should add IP addressing and subnet validation before attempting protocol-level simulation.

## Deploy
Upload `index.html` to any static host such as Netlify or GitHub Pages. No server-side configuration is required.
