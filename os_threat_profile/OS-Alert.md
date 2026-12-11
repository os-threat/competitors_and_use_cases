# OS-Alert

Month-12 launch profile for the native OCSF alert application. This describes the product to be launched after twelve months of funding. It is the comparison source for OS-Alert.

- **Vendor:** OS Threat Pty Ltd
- **Kind:** Native application, built in the OS Threat CMS and low-code Flow APIs
- **Horizon:** Month-12 launch
- **Standard:** OCSF
- **Sources:** this brief; launch inventory in the OS Threat planning notes

## What it is

Query OCSF alerts from a SIEM and start an OS-Triage incident, or a Kestrel hunt, or a CACAO playbook.

The app holds the summary alert, not the SIEM's underlying event detail. OCSF is the vendor-neutral shape of that summary. The source deck cites OCSF as the event model supported across a large vendor set, which is why a single summary view can sit in front of more than one SIEM.

Starting an incident, a hunt, or a playbook is a handoff. OS-Alert does not become the incident record, the hunt runtime, or the playbook engine. Those remain OS-Triage, platform Kestrel, and platform CACAO.

## Features

| Feature | What the product does |
| --- | --- |
| Query OCSF alerts | Query summary alerts from an external SIEM in OCSF form |
| Summary, not detail | Keep the alert summary. Leave the raw SIEM event in the SIEM |
| Start an incident | Open an OS-Triage incident from a summary alert |
| Start a hunt | Open a Kestrel hunt on the platform from a summary alert |
| Start a playbook | Open a CACAO playbook, designed in Roaster and run by SOARCA, from a summary alert |

## Integrations

| Other part of OS Threat | Direction |
| --- | --- |
| External SIEM | Source of OCSF summary alerts |
| OS-Triage | A summary alert can start an incident |
| Platform Kestrel and STIX-Shifter | A summary alert can start a hunt |
| Platform CACAO Roaster and SOARCA | A summary alert can start a playbook |

## NIST CSF categories (1)

Listed in the same way as the competitor product pages. The incident, the hunt, and the playbook keep their categories on OS-Triage and the platform.

- DE.AE — Adverse Event Analysis

## Absence

OS-Alert is not a SIEM. It does not retain raw event detail, and it does not replace OS-Triage, Kestrel, or CACAO.

Comparisons that use this profile: [OS Threat vs Filigran](OS-Threat-vs-Filigran.md), [OS Threat vs all competitors](OS-Threat-vs-All-Competitors.md).
