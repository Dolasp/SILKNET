# SILKNET v0.6 — Advanced Systems & Research Lab

A single browser-based visual learning environment for networking and communications engineering. Open `index.html` in a modern browser. No installation, backend, API key or build process is required.

## Preserved from v0.5
- Six guided foundation lessons and quizzes.
- Network topology builder, IPv4 configuration, subnet checks, packet-path visualization and failure experiments.
- Adaptive skill diagnostic, packet inspector, VLAN segmentation, weighted route comparison and basic performance calculations.
- VLSM address planner, strict-priority QoS experiment and network incident command exercise.
- Instructor session designer, printable classroom brief, assessment rubric and browser-local persistence.

## Added in v0.6 — Systems & Research Lab

### TCP congestion-window experiment
- Configurable initial congestion window, slow-start threshold, RTT rounds and loss round.
- Displays round-by-round congestion-window trace and a plotted cwnd curve.
- Uses a clearly stated Reno-style teaching approximation: exponential slow start, additive increase, and timeout-style multiplicative decrease.

### M/M/1 queueing model
- Computes utilization, mean time in system, mean queue wait, mean number in system and mean queue length.
- Explicitly detects the unstable case where arrival rate is greater than or equal to service rate.
- Plots the nonlinear delay increase as utilization approaches saturation.

### Digital modulation / BER explorer
- Compares BPSK, QPSK, 16-QAM and 64-QAM.
- Estimates uncoded BER under an AWGN assumption using standard theoretical approximations.
- Shows bits per symbol and ideal spectral efficiency, with a BER-versus-Eb/N0 sweep.

### Experiment notebook
- Records experiment parameters and results in the current page session.
- Exports results as CSV for lab reports and analysis.

## Classroom and research use
A suggested activity is **brief → model → perturb → measure → defend**. Ask students to predict outcomes before running a model, vary one parameter at a time, preserve result evidence, and explain why the model's assumptions matter. For postgraduate discussion, compare analytical results with ns-3, Mininet, Linux traffic control, SDR measurements or a controlled hardware testbed.

## Model limitations
SILKNET is a visual educational prototype, not a production network emulator, packet capture tool or RF test instrument. The topology lab remains graph-based. TCP, M/M/1 and BER tools are analytical/illustrative models, not live traffic simulation. The TCP experiment omits several modern TCP mechanisms and variants; the M/M/1 model assumes Poisson arrivals, exponential service and one server; BER estimates assume uncoded AWGN and ideal synchronization. The QoS model is strict-priority arithmetic, not a vendor scheduler. Validate protocol-specific and research claims against primary references and real testbeds before using them as experimental evidence.

## Deployment
Upload `index.html` to GitHub Pages, Netlify or another static host. No build step is required.
