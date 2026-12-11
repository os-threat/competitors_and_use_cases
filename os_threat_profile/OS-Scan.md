# OS-Scan

Month-12 launch profile for the native scanning and OSINT application. This describes the product to be launched after twelve months of funding, grounded in the current combined scanning, OSINT, and Caldera prototype. It is the comparison source for OS-Scan.

- **Vendor:** OS Threat Pty Ltd
- **Kind:** Native application, built in the OS Threat CMS and low-code Flow APIs
- **Horizon:** Month-12 launch
- **Lineage:** A semantic upgrade of SpiderFoot. SpiderFoot is the ancestor, not a product in the competitor set
- **Sources:** this brief; launch inventory in the OS Threat planning notes

## What it is

Run DSL workflow scan sequences including CLI apps, OSINT APIs, and Caldera tests. The sequence produces a context graph based on a shared ontology.

Each tool's output is converted into that ontology and added to the same context graph, so successive tools accumulate one investigation rather than a folder of unrelated reports. The catalogue aims to cover open-source CLI apps with their options, and adding another CLI app is how the catalogue grows.

Caldera itself runs as a service on the OS Threat platform. OS-Scan calls Caldera's API because that service is in the common platform. This profile owns the scan workflow that includes a Caldera test. The platform profile owns the Caldera service.

The context graph is the output of a scan. It is not the STIX incident. An incident stays in OS-Triage. The two meet through the platform APIs.

## Features

| Feature | What the product does |
| --- | --- |
| DSL scan sequences | Run CLI apps, OSINT APIs, and Caldera tests in sequence or in parallel |
| CLI catalogue | Support open-source CLI apps, including their options, and add further CLIs without a new product |
| OSINT APIs | Call OSINT APIs as steps in the same workflow |
| Attack-surface scanning | Scan the attack surface and report exposures. Scanning only |
| Caldera tests from the scan | Call the platform Caldera API as a step in the workflow |
| Context graph | Write every step's output into one graph on a shared ontology |
| Atoms of knowledge | Pull entities and relationships in the manner of a Maltego investigation, into the context graph rather than a transform canvas |

## Integrations

| Other part of OS Threat | Direction |
| --- | --- |
| Platform Caldera | OS-Scan calls the Caldera API to run an adversary-emulation test inside a scan sequence |
| Platform service manager | CLI tools and OSINT API connectors run as services behind the workflow |
| OS-Triage | A scan's context graph is a separate output. It can inform an incident through the platform API. It does not replace the incident |

## NIST CSF categories (4)

Listed in the same way as the competitor product pages. Caldera's own testing categories sit on the platform profile, so a Caldera step inside a scan is not listed a second time here.

- ID.AM — Asset Management
- DE.CM — Continuous Monitoring
- ID.RA — Risk Assessment
- DE.AE — Adverse Event Analysis

## Absence

OS-Scan does not update software versions and does not include mobile-device management. The Intel 471 Attack Surface Protection comparison is scanning only. There is no software-update protection.

OS-Scan does not store the STIX incident, query OCSF alerts, or execute CACAO playbooks.

Comparisons that use this profile: [OS Threat vs Filigran](OS-Threat-vs-Filigran.md), [OS Threat vs all competitors](OS-Threat-vs-All-Competitors.md).
