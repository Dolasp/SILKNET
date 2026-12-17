# SILKNET v0.3 — Integrated Networking Foundations Lab

A beginner-focused, browser-based networking learning environment for engineering students. The Learn, Network Lab and Challenges areas share one local simulation model.

## Run locally
Open `index.html` in a modern browser. No installation, backend, API key, or build step is required.

## Included
- Six guided beginner lessons: network fundamentals, devices, topology, packets, IPv4 addressing, subnet masks and default gateways.
- One shared network canvas with computers, switches, routers and servers.
- Select a device and configure its IPv4 address, subnet mask and optional default gateway.
- IPv4 and contiguous subnet-mask validation, duplicate-IP conflict checks, network address, broadcast address, prefix length and usable-host calculation.
- Send a packet to run a basic endpoint configuration check and graph-path connectivity test.
- Detect when the destination is outside the source subnet and explain the default-gateway requirement.
- Connect devices, fail and restore links, toggle devices and observe an alternate graph path.
- Beginner redundancy challenge.
- Learning progress and lab configuration saved in browser local storage on the same browser/device.
- Responsive dark dashboard interface.

## Important educational limitations
This is still an educational prototype, not a real TCP/IP stack or production network simulator.
- IPv4 address and subnet calculations are implemented locally.
- The topology path search is graph-based and does not implement Ethernet switching, ARP, router interfaces, routing tables, ICMP, TCP/UDP, VLANs, packet queues or real traffic.
- Cross-subnet behavior only checks for a configured gateway matching an online router node. It does not perform actual router forwarding.
- Packet animation and hop count are illustrative; they are not real latency or throughput measurements.
- Progress is stored locally in the browser and is not synced across devices or users.

## Deploy
Upload `index.html` to any static host such as Netlify or GitHub Pages. No server-side configuration is required.
