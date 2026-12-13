## TelcoSec HomeLabs

TelcoSec-HomeLabsHands on telecommunications security home labs, self-hosted testbeds, capture-the-flag (CTF) scenarios, and architectural notes covering legacy, 4G LTE, and 5G networks.

## Disclaimer
All labs, configurations, and utilities in this organization are intended strictly for authorized security research, education, and lab environments on isolated hardware or networks you own or have explicit permission to test.OverviewTelcoSec-HomeLabs documents how to build, operate, and break/defend realistic telecom security labs at home or in a small lab rack. Rather than relying solely on cloud sandboxes, these repositories focus on reproducible deployments, packet visibility, and protocol-level understanding across radio, core, and signaling planes.

Key Focus Areas

- Radio Access Network (RAN) & SDR: Exploring RF concepts, base station/gNodeB setups, and lab configurations using software-defined radios and open-source RAN stacks.

- Core & Signaling Planes
Studying mobility management, session handling, subscriber authentication, and core network protocols across generations (e.g., SS7/SIGTRAN, Diameter, GTP, PFCP, HTTP/2 SBA).

- Packet Capture & Telemetry: Instrumenting labs with PCAP capture, protocol decoders, flow logs, and detection/monitoring rules.
- Lab Automation & Infrastructure: Containerized or VM-based deployments, network namespaces/VLANs, and repeatable lab teardown/reset workflows.


## Repositories & Lab Modules
Update the table below as you add or link repositories under TelcoSec-HomeLabs:

Repository / ModuleLayer / DomainStatusDescriptionlab-templateGeneral / InfraPlannedBaseline structure, lab rules, and environment setupran-sdr-labRAN / RFPlannedSoftware-defined radio and open RAN lab notes/configscore-4g-5g-labEPC / 5GCPlannedOpen-source 4G/5G core testbed and signaling capturessignaling-securitySS7 / Diameter / SBAPlannedProtocol analysis, threat scenarios, and detectionsctf-challengesScenarios / ExercisesPlannedGuided home-lab tasks and writeupsLab Safety & Operational GuidelinesIsolate RF & Network Traffic: Use shielded cables, attenuators, or Faraday enclosures when testing RF transmissions—never transmit on licensed bands without proper authorization and compliance. 

Keep lab traffic segmented from home/production networks.Keep Secrets Out of Git: Never commit real IMSI/SUPI values, Ki/OPc keys, eSIM profiles, credentials, API tokens, or sensitive PCAPs containing real subscriber data.

## Document Assumptions
Clearly state software versions, topology diagrams, and expected vs. observed behavior so others (and future you) can reproduce results.


## Contributing & Structure

- Issues & Discussions: Use GitHub Issues for lab bugs, setup questions, or new scenario ideas.
- Pull Requests: Keep changes focused, include clear setup/verification steps, and sanitize any sample configs or captures.
