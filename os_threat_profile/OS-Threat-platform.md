# OS Threat platform

Month-12 launch profile for the OS Threat Electron platform and the third-party applications it hosts. The three native applications, OS-Triage, OS-Scan, and OS-Alert, have their own profiles. This document is the comparison source for the platform.

- **Vendor:** OS Threat Pty Ltd
- **Kind:** Integration platform
- **Horizon:** Month-12 launch. Everything in the incident-management deck is in this launch, tightly integrated
- **Sources:** `sources/.seed/Why OS-Threat Incident Management is Next Level v9.pptx`; service-manager description in the OS Threat planning notes; this brief

## What it is

OS Threat is an installable Electron application for Windows, Mac, and Linux. A service manager inside it loads services into sandboxes, gives a service a localhost port, and gives it a tab when the service has a user interface. Services call each other through APIs. Headless services stay on their port with no tab.

The native applications are built in the CMS and the low-code Flow APIs, and they persist in TypeDB. They appear as tabs beside the third-party apps. Their behaviour is specified in their own profiles. This profile specifies the shell and the third-party functions.

Users send data between apps through those APIs. The links that the launch depends on are:

- OS-Scan calls the Caldera API to run a test inside a scan sequence
- OS-Alert starts an OS-Triage incident, a Kestrel hunt, or a CACAO playbook from an OCSF summary alert
- OS-Triage embeds four iframes: Attack Navigator, ATLAS Navigator, Malware MBC Navigator, and Attack Flow Builder, specified in the OS-Triage profile
- capa reads CAPE output and Ghidra output into one malware review

## Third-party functions

Each row has one home. The native profiles point here. They do not restate the service.

| Function | Application | What the product does |
| --- | --- | --- |
| Hunt across SIEMs | OCA Kestrel and STIX-Shifter | One hunt language across the systems STIX-Shifter connects. The source deck says 35 systems, including OCSF and OpenTelemetry. Hunts run in Jupyter. Results use the observable types OS-Triage can hold |
| Design playbooks | CACAO Roaster | Design, edit, sign, and verify OASIS CACAO playbooks in a web app |
| Run playbooks | CACAO SOARCA | Execute CACAO playbooks through an API, including OpenC2. Server, with no UI of its own. Roaster and SOARCA work as a pair |
| Adversary emulation | MITRE Caldera | Test systems against ATT&CK techniques. Framework with plugins and agents on assets. Runs as a platform service. OS-Scan calls its API |
| Security posture | CISA CSET | Step through an evaluation of IT and ICS security posture and produce the NIST posture report from the tool's own standards set |
| Defence knowledge and CAD graph | MITRE D3FEND | Catalogue of defensive techniques related to ATT&CK, and a Cyber Attack-Defense graph for one engagement, used against an incident OS-Triage holds |
| Static malware analysis | capa | Static analysis to ATT&CK and MBC, with a web UI. Also displays CAPE JSON, and can take Ghidra output |
| Dynamic malware analysis | CAPE v2 | Execute a sample in a sandbox, record behaviour, and collect artefacts. Output is reviewed in capa |
| Reverse engineering | NSA Ghidra | Reverse engineering with the major functions of a software reverse-engineering suite. Output can feed capa and MBC. The deck says it has published advisories and must run isolated in a sandbox that hosts VirtualBox |

## Features of the shell

| Feature | What the product does |
| --- | --- |
| Electron shell | One installable app, with a tab per service that has a UI |
| Service manager | Start sandboxed services from their repositories, each on its own port |
| API fabric | Apps exchange data by API. Native apps call third-party APIs, including Caldera, Kestrel, and CACAO |
| CMS and Flow | The construction kit for OS-Triage, OS-Scan, and OS-Alert |
| TypeDB | Persistence for the native applications |

## NIST CSF categories (5)

Listed in the same way as the competitor product pages. Categories follow the service that does the work.

- DE.AE — Adverse Event Analysis
- DE.CM — Continuous Monitoring
- ID.RA — Risk Assessment
- RS.MA — Incident Management
- RS.MI — Incident Mitigation

## Absence

The platform does not, by hosting these tools, perform software-update protection or mobile-device management. Scanning and exposure stay in OS-Scan, and that profile records the same absence.

The four iframes, including Attack Flow Builder, are part of the OS-Triage UI, not separate platform products.

Comparisons that use this profile: [OS Threat vs Filigran](OS-Threat-vs-Filigran.md), [OS Threat vs all competitors](OS-Threat-vs-All-Competitors.md).
