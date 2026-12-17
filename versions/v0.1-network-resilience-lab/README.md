# SILKNET — Network Resilience Lab (MVP 0.1)

A deployable, static browser prototype for building simulated networks, injecting failures, testing shortest-path rerouting, and exporting a JSON report.

## Run locally
Open `index.html` in a modern browser. No build step, package installation, backend, account, or external API is required.

For a local development server:
```bash
python -m http.server 8000
```
Then visit http://localhost:8000.

## Deploy
### Netlify
1. Extract the ZIP.
2. Drag the `silknet` folder (or the extracted folder containing `index.html`) into Netlify Drop.
3. Netlify will publish the static site.

### GitHub Pages
1. Create a repository and upload `index.html`.
2. In repository Settings → Pages, select deploy from the `main` branch and `/ (root)`.
3. Save and wait for the deployment URL.

## MVP features
- Add, move, connect, and remove simulated nodes and links.
- Simulate link failure, node failure, congestion, suspicious-node isolation, and shared cloud outage.
- Find a shortest-hop route with breadth-first search (BFS).
- Highlight a working route and display reachability, delivery estimate, active nodes/links, and route calculation time.
- Export a JSON experiment report.

## Important limitations
- This is a local graph simulation, not a real networking product.
- No real traffic is sent, no external system is contacted, and no real cyberattack is performed.
- Reachability is graph-based. Delivery estimate and recovery calculation time are simplified educational indicators, not validated network performance measurements.
- "Suspicious node" is modeled as a locally flagged node whose links are excluded from routing; this is not real intrusion detection.
- Shared cloud outage marks nodes with the `Cloud` role as unavailable. It does not model every possible cloud dependency.
- There is no multiplayer, login, persistence, backend, or production security in this MVP.

## Suggested next experiments
1. Compare a baseline topology with a redundant topology under the same failure set.
2. Add link weights for latency and congestion-aware routing.
3. Model shared physical dependencies (e.g. multiple links on the same fiber/ISP).
4. Add repeatable scenario seeds and run batches to compare recovery and delivery metrics.
