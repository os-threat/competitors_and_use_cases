# OS Threat vs Filigran

Comparison of the month-12 OS Threat portfolio with Filigran's three products. Filigran also appears beside the rest of the set in [OS Threat vs all competitors](OS-Threat-vs-All-Competitors.md). A **yes** means the product or company page lists the capability. An empty cell means it does not. There is no 0–5 score.

OS Threat is [OS-Triage](OS-Triage.md), [OS-Scan](OS-Scan.md), [OS-Alert](OS-Alert.md), and the [OS Threat platform](OS-Threat-platform.md), rolled up for [OS Threat Pty Ltd](OS-Threat-Pty-Ltd.md). Filigran is OpenCTI, OpenBAS, and OpenERM, from `sources/.seed/`.

Filigran is a funded threat-intelligence company (about 290 staff, the XTM suite). OS Threat Pty Ltd is pre-funding, 5 staff, Sydney. This comparison is about listed product scope, not company scale.

## What each portfolio is for

Filigran stores threat intelligence in OpenCTI, runs breach-and-attack exercises in OpenBAS, and evaluates risk from that intelligence in OpenERM. OpenBAS lists Caldera as an integration. OpenBAS is the simulation product. It is not an OSINT scanner.

OS Threat prepares incidents and sightings for ASD, GCHQ, and CISA in OS-Triage, collects OSINT and scans the attack surface in OS-Scan, and queries OCSF summary alerts in OS-Alert. The platform hosts the third-party tools those apps call: Caldera, CACAO, Kestrel, the malware bench, CSET, and D3FEND.

## NIST categories by company

| Category | What the category covers | OS Threat | Filigran |
| --- | --- | --- | --- |
| DE.AE Adverse Event Analysis | Analyze events that may be harmful | yes | yes |
| DE.CM Continuous Monitoring | Keep watching assets and activity | yes | yes |
| ID.AM Asset Management | Identify the assets the organization depends on | yes |  |
| ID.IM Improvement | Find improvements in how cyber risk is managed |  | yes |
| ID.RA Risk Assessment | Assess the risks those assets and events create | yes | yes |
| PR.AT Awareness and Training | Train people to do their jobs with cyber risk in mind |  | yes |
| RS.AN Incident Analysis | Analyze an incident | yes | yes |
| RS.CO Incident Response Reporting and Communication | Report and communicate during response | yes | yes |
| RS.MA Incident Management | Manage the incident itself | yes | yes |
| RS.MI Incident Mitigation | Act to contain or reduce the incident | yes | yes |
| **Listed categories** |  | **8** | **9** |

Seven categories are shared. The portfolios are not "the same eight, plus one."

- **OS Threat only: ID.AM.** OS-Scan discovers assets and the attack surface. None of OpenCTI, OpenBAS, or OpenERM lists asset management.
- **Filigran only: PR.AT and ID.IM.** Both are carried by OpenBAS. The product text is an exercise loop: scenarios, feedback on how people and tools respond, skill improvement after the simulation. The Filigran vendor page also tags OpenCTI with ID.IM. The OpenCTI extract does not describe a training or improvement program.

## NIST categories by product

| Category | OS-Triage | OS-Scan | OS-Alert | Platform | OpenCTI | OpenBAS | OpenERM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DE.AE | yes | yes | yes | yes | yes | yes |  |
| DE.CM |  | yes |  | yes |  | yes |  |
| ID.AM |  | yes |  |  |  |  |  |
| ID.IM |  |  |  |  | yes | yes |  |
| ID.RA |  | yes |  | yes | yes | yes | yes |
| PR.AT |  |  |  |  |  | yes |  |
| RS.AN | yes |  |  |  | yes | yes |  |
| RS.CO | yes |  |  |  | yes |  |  |
| RS.MA | yes |  |  | yes | yes |  |  |
| RS.MI |  |  |  | yes |  | yes |  |
| **Listed categories** | **4** | **4** | **1** | **5** | **6** | **7** | **1** |

OS-Alert's mitigation cell is empty on purpose. Starting a playbook is a handoff. `RS.MI` stays on the platform, where SOARCA runs the playbook. OpenERM lists only `ID.RA`.

Against any one Filigran product, the OS Threat portfolio lists more categories (8 against 6, 7, and 1). Against the three products together, Filigran lists one more category, and the unmatched pair is `ID.IM` plus `PR.AT` against `ID.AM`.

## Features

Same marking. "Yes" follows the profile or the CyberExchange extract. A shared NIST category often hides a different feature.

| Feature | OS Threat | Where | Filigran | Where |
| --- | --- | --- | --- | --- |
| STIX threat-intelligence store | yes | OS-Triage, base dialect | yes | OpenCTI knowledge hypergraph |
| Native STIX incident and sighting, able to be sent to ASD, GCHQ, or CISA | yes | OS-Triage |  | OpenCTI lists incident-related categories. The OS Threat deck says an incident itself is outside the STIX set OpenCTI shares |
| Eight dialects on one incident, including ATLAS, Malware MBC, Indicators of Behavior, Attack Flow, and the US DoD incident model | yes | OS-Triage |  | OpenCTI describes standard STIX and ATT&CK |
| Attack Navigator, ATLAS Navigator, Malware MBC Navigator, and Attack Flow Builder as iframes. Objects are dragged into the sighting or incident | yes | OS-Triage |  |  |
| Evidence model for analysis of competing hypotheses | yes | OS-Triage |  |  |
| OCSF summary alerts from a SIEM, able to start an incident, a hunt, or a playbook | yes | OS-Alert |  |  |
| Hunt language across many SIEMs (Kestrel and STIX-Shifter, 35 systems on the source deck) | yes | Platform |  |  |
| CACAO playbooks, designed in Roaster and run by SOARCA | yes | Platform |  | OpenCTI lists automation and case management, not CACAO |
| Malware static analysis, dynamic sandbox, and reverse engineering (capa, CAPE v2, Ghidra), read out as ATT&CK and MBC | yes | Platform |  |  |
| OSINT collection: DSL sequences of CLI apps and OSINT APIs, each option available, results folded into one context graph | yes | OS-Scan |  | OpenCTI ingests intelligence feeds. It does not describe a CLI or OSINT-API workbench |
| Attack-surface scanning, without software-update protection | yes | OS-Scan |  |  |
| Adversary emulation | yes | Caldera, called by OS-Scan | yes | OpenBAS. The OpenBAS page lists Caldera as an integration |
| Exercise feedback, team skill building, and post-exercise improvement |  |  | yes | OpenBAS. This is the text behind `PR.AT` and `ID.IM` |
| Named risk product driven by threat intelligence |  | Risk findings are scan results, Caldera tests, and a CSET posture report, all under `ID.RA` | yes | OpenERM, two features, tagged only `ID.RA`, described as scheduled for early 2025 |
| NIST posture evaluation written up from a control questionnaire | yes | CISA CSET on the platform |  | OpenBAS evaluates posture by exercising people and tools, not by a CSET-style control report |
| Defence graph for one incident (D3FEND CAD) | yes | Platform, used against an OS-Triage incident |  |  |

## How the shared categories differ

**Incident reporting.** `RS.AN`, `RS.CO`, and `RS.MA` are on both OpenCTI and OS-Triage. OpenCTI's extract is a threat-intelligence graph, case handling, and sharing of intelligence. OS-Triage's record is the incident and the sighting, with the dialects and the four iframes, prepared for a national authority. The category names match. The object being shared does not.

**Alerts, playbooks, and malware.** OS-Alert, CACAO, and the malware bench are listed for OS Threat and not for Filigran. They do not add a NIST category, because Filigran already lists `DE.AE`, `RS.MA`, and `RS.MI` for other work: event analysis, case management, and the mitigation side of an exercise.

**OSINT.** OpenBAS is not this row. It is the Caldera-class product: scenarios, purple-team checks, and skill improvement. OS-Scan is the OSINT and scanning row. Filigran has no matching extract. `ID.AM` is the one category that records the asset-discovery half. The CLI catalogue, the OSINT APIs, and the context graph sit inside `DE.AE`, `DE.CM`, and `ID.RA`, which Filigran lists for threat analysis, exercise monitoring, and risk.

**Risk and NIST documents.** OpenERM does not add a category beyond `ID.RA`, which OS Threat already lists. Its extract does not say it is built on NIST control documents. The control-questionnaire report in this set is CSET, on the OS Threat platform, also under `ID.RA`. OpenBAS's extra categories are the training loop, not a deeper NIST document set.

## Reading the counts

Filigran lists 9 categories and OS Threat lists 8. That count favors Filigran by one name, `ID.IM`, with `PR.AT` exchanged against `ID.AM`.

On the features in the table above, OS Threat lists the incident dialects, the four iframes, OCSF alerts, CACAO, the malware bench, OSINT collection, attack-surface scanning, and CSET. Filigran lists the threat-intelligence store, OpenBAS exercises and the training loop, and OpenERM. Simulation exists on both sides. OSINT collection does not appear on the Filigran side.
