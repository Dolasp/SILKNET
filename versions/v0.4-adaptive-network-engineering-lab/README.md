# SILKNET v0.4 — Adaptive Network Engineering Lab

A single browser-based visual learning environment for engineering students at beginner, intermediate and advanced levels.

## Run
Open `index.html` in a modern browser. No installation, backend, API key or build process is required.

## Preserved from v0.3
- Six guided foundation lessons and quizzes.
- Network topology builder with computers, switches, routers and servers.
- IPv4 configuration, subnet-mask validation, duplicate-address checks and subnet calculator.
- Simplified packet path, link/device failure and alternate-path demonstration.
- Existing beginner redundancy challenge.
- Browser-local progress and network persistence.

## Added in v0.4
- Five-question skill diagnostic with Foundation, Engineering and Advanced recommendations. Tracks are recommendations, not locked content.
- Packet Inspector: illustrative TCP web, UDP voice and DNS encapsulation views.
- VLAN Segmentation Lab: demonstrates same-VLAN Layer-2 reachability and the need for Layer-3 routing between VLANs.
- Weighted Route Selection: compare two candidate paths using configurable link costs.
- Performance Lab: calculate simplified serialization delay, latency estimate and loss-adjusted rate.
- Engineering Missions: campus segmentation, branch connectivity diagnosis and resilience/common-failure-domain analysis.
- Shared workspace and local persistence retained.

## Important limitations
This is a visual educational simulator, not a real network emulator or packet capture tool. It does not generate or capture live traffic. TCP/UDP/DNS packet fields are representative teaching examples; VLAN logic, route cost and performance indicators are simplified models. The original network builder still uses graph connectivity and does not implement Ethernet switching, ARP, router interfaces, routing protocols, ICMP, TCP/UDP stacks, queues, ACL enforcement or real throughput. The performance panel uses transparent elementary calculations, not measured network performance.

## Deployment
Upload `index.html` to GitHub Pages, Netlify or another static host. No build step is needed.
