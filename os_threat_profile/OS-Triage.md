# OS-Triage

Month-12 launch profile for the native STIX incident application. This describes the product to be launched after twelve months of funding, grounded in the current prototype. It is the comparison source for OS-Triage. It does not restate the third-party services that live in [OS-Threat-platform.md](OS-Threat-platform.md).

- **Vendor:** OS Threat Pty Ltd
- **Kind:** Native application, built in the OS Threat CMS and low-code Flow APIs
- **Horizon:** Month-12 launch
- **Buyer:** Teams who must send incidents and sightings to ASD, GCHQ, or CISA
- **Sources:** `sources/.seed/Why OS-Threat Incident Management is Next Level v9.pptx`; this brief

## What it is

OS-Triage is the incident record. An analyst composes one STIX 2.1 incident, or a sighting, and that record can carry threat intelligence together with the higher dialects below. Threat intelligence is in the product. The part that distinguishes it from a threat-intelligence platform is the native incident and sighting, and the range of dialects held on that one object.

The launch claim, to be tested in the market comparison, is that this incident can be sent to a national authority. OpenCTI, on the source deck's account, carries standard STIX and MITRE ATT&CK, and an incident itself is not part of that shareable set.

The composer is a CMS screen: breadcrumb `OS-Triage → An Incident → Composer`, with the incident's own views for attack flow, behaviours, sightings, tasks, impacts, events, the user, and the company. Persistence for the native apps is TypeDB. Data moves to other apps through the platform APIs.

## Dialects on the incident

The deck stacks eight dialects, about 140 concepts, from raw indicators up to the sequence of an attack. The object types belong to OS-Triage. Where a dialect also has a runtime or a navigator, that runtime is named in the other profile and is not described again here.

| Dialect | What the incident holds |
| --- | --- |
| STIX 2.1 threat intelligence | SCOs, SDOs, relationship objects, and markings. The base set used for indicators of compromise |
| MITRE ATT&CK | Enterprise, Mobile, and ICS tactics, techniques, and procedures |
| MITRE ATLAS | AI tactics, techniques, and mitigations |
| Malware MBC | Malware objectives, behaviours, and methods. The deck title spells this MCB; the catalogue is MBC |
| OCA Kestrel observables | The cyber-observable types a hunt can return. The hunt runtime is the platform's Kestrel service |
| OCA Indicators of Behavior | Dynamic patterns between an indicator and a TTP, able to drive a CACAO playbook |
| CTID Attack Flow | The sequence of actions, conditions, operators, and assets |
| US DoD incident core, extended by OS Threat | Incident, event, task, impact, and sequence, plus sighting context. OS Threat adds an evidence model for analysis of competing hypotheses, and attaches behaviours and attack-flow to the incident |

## Iframes

The OS-Triage UI embeds four iframes. The analyst drags a framework object from an iframe into the sighting or the incident report.

| Iframe | Framework | What the analyst drags in |
| --- | --- | --- |
| Attack Navigator | MITRE ATT&CK | Tactics, techniques, and related ATT&CK objects |
| ATLAS Navigator | MITRE ATLAS | AI tactics, techniques, and mitigations |
| Malware MBC Navigator | Malware Behavior Catalog | Objectives, behaviours, and methods |
| Attack Flow Builder | CTID Attack Flow | The sequence of adversary actions, conditions, operators, and assets |

These four iframes are part of this application. D3FEND's attack-defence graph is a platform service used against an incident, and it is specified in the platform profile.

## Features

| Feature | What the product does |
| --- | --- |
| Native STIX incident | Compose and keep an incident as STIX, including the US DoD incident objects and the OS Threat evidence extension |
| Sightings | Record a sighting and attach framework objects dragged from the four iframes |
| Eight dialects, one record | Hold the dialects in the table above on the same incident, so the report is wider than indicators plus ATT&CK |
| Attack Flow Builder | Author an attack flow in the fourth iframe and keep that flow on the incident |
| Evidence model | Record evidence for analysis of competing hypotheses |
| National reporting | Prepare the incident and its sightings for ASD, GCHQ, or CISA |
| Accept a start from OS-Alert | Open an incident that OS-Alert started from an OCSF summary alert |
| Hold hunt results | Store Kestrel observable types returned by a platform hunt |

## Integrations

| Other part of OS Threat | Direction |
| --- | --- |
| OS-Alert | An OCSF summary alert can start an incident here |
| Platform Kestrel | A hunt's observables can be held on the incident |
| Platform CACAO | An indicator-of-behavior on the incident can drive a playbook that SOARCA runs |
| Platform D3FEND | The CAD graph is opened against an incident this app holds |
| Four iframes | Attack Navigator, ATLAS Navigator, Malware MBC Navigator, and Attack Flow Builder |

## NIST CSF categories (4)

Listed in the same way as the competitor product pages. A category is listed where this application does the work. Hunts, playbooks, and the CAD graph keep their categories on the platform profile.

- DE.AE — Adverse Event Analysis
- RS.AN — Incident Analysis
- RS.CO — Incident Response Reporting and Communication
- RS.MA — Incident Management

## Absence

OS-Triage does not collect OSINT, scan an attack surface, query the SIEM, run malware, or emulate an adversary. Those are OS-Scan, OS-Alert, and the platform services.

Comparisons that use this profile: [OS Threat vs Filigran](OS-Threat-vs-Filigran.md), [OS Threat vs all competitors](OS-Threat-vs-All-Competitors.md).
