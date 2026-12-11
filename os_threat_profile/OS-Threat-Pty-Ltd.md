# OS Threat Pty Ltd

Company rollup for the month-12 launch. Identity is as briefed. The tables add together the four product profiles. Feature prose stays in those profiles.

- **Legal name:** OS Threat Pty Ltd
- **Headquarters:** Sydney, Australia
- **Staff:** 5
- **Stage:** Pre-funding
- **Products:** 4

No funding total, revenue, or customer list is stated here. Those figures have not been supplied.

## Products

| Product | Kind | Profile |
| --- | --- | --- |
| OS-Triage | Native STIX incident and sighting application | [OS-Triage.md](OS-Triage.md) |
| OS-Scan | Native DSL scanning and OSINT application | [OS-Scan.md](OS-Scan.md) |
| OS-Alert | Native OCSF summary-alert application | [OS-Alert.md](OS-Alert.md) |
| OS Threat platform | Electron service manager and third-party applications | [OS-Threat-platform.md](OS-Threat-platform.md) |

OS-Triage, OS-Scan, and OS-Alert are built in the CMS and Flow APIs. The platform hosts them in tabs beside the third-party services and carries data between them by API.

## NIST CSF categories (8)

Union of the categories in the four profiles, in the same form as a competitor vendor page. A product is named only where that profile lists the category. The side-by-side marking against competitors is in [NIST-coverage.md](NIST-coverage.md).

| NIST CSF Categories | Products |
| --- | --- |
| DE.AE — Adverse Event Analysis | OS-Triage, OS-Scan, OS-Alert, OS Threat platform |
| DE.CM — Continuous Monitoring | OS-Scan, OS Threat platform |
| ID.AM — Asset Management | OS-Scan |
| ID.RA — Risk Assessment | OS-Scan, OS Threat platform |
| RS.AN — Incident Analysis | OS-Triage |
| RS.CO — Incident Response Reporting and Communication | OS-Triage |
| RS.MA — Incident Management | OS-Triage, OS Threat platform |
| RS.MI — Incident Mitigation | OS Threat platform |

`ID.IM`, `PR.AT`, `PR.IR`, and `PR.PS` appear on some competitor pages and are not listed for OS Threat.

## Features

One row per claim. The home profile is the only full description.

| Feature | Home |
| --- | --- |
| Native STIX incident, with the US DoD incident objects and the OS Threat evidence extension | OS-Triage |
| Sightings, with objects dragged from the four iframes | OS-Triage |
| Eight dialects on one incident | OS-Triage |
| Attack Flow Builder iframe | OS-Triage |
| Incidents and sightings prepared for ASD, GCHQ, or CISA | OS-Triage |
| DSL scan sequences of CLI apps, OSINT APIs, and Caldera tests | OS-Scan |
| Attack-surface scanning and OSINT collection | OS-Scan |
| Context graph on a shared ontology | OS-Scan |
| Query OCSF summary alerts from a SIEM | OS-Alert |
| Start an incident, a Kestrel hunt, or a CACAO playbook from a summary alert | OS-Alert |
| Electron shell, service manager, tabs, and per-service ports | OS Threat platform |
| API fabric among native apps and third-party services | OS Threat platform |
| Kestrel and STIX-Shifter hunts across the deck's 35 systems | OS Threat platform |
| CACAO Roaster and SOARCA playbooks | OS Threat platform |
| Caldera adversary-emulation service, called by OS-Scan | OS Threat platform |
| CISA CSET posture reports | OS Threat platform |
| D3FEND catalogue and CAD graph | OS Threat platform |
| capa, CAPE v2, and Ghidra malware bench | OS Threat platform |

## Absence

Software-update protection and mobile-device management are not in the launch product. OS-Scan's attack-surface coverage is scanning only.

The company does not claim a second copy of any feature above. Caldera the service is the platform. The scan step that calls it is OS-Scan. The OCSF query is OS-Alert. The incident is OS-Triage.
