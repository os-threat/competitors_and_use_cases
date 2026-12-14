# OS Threat competitors and use cases

Documentation index for the OS Threat product, its competitors, the competitive comparisons, and the use cases. This page lists every document in the repository. Each markdown file links back here from the top and from the bottom.

Repository: [os-threat/competitors_and_use_cases](https://github.com/os-threat/competitors_and_use_cases)

## Contents

1. [Overview of the repository](#1-overview-of-the-repository)
2. [Key presentations](#2-key-presentations)
3. [Profile of OS Threat and products](#3-profile-of-os-threat-and-products)
4. [Profile of main and niche competitors](#4-profile-of-main-and-niche-competitors)
5. [Profile of OpenCTI competitors](#5-profile-of-opencti-competitors)
6. [Profile of companies](#6-profile-of-companies)
7. [Competitive analysis](#7-competitive-analysis)
8. [Cybersecurity professionals](#8-cybersecurity-professionals)
9. [Cybersecurity educators](#9-cybersecurity-educators)
10. [Enterprises](#10-enterprises)
11. [Summary and conclusions](#11-summary-and-conclusions)

## 1. Overview of the repository

This repository is the source library for two briefings. One briefing covers the product and the competitive set. The other covers who will install OS Threat and who will use it regularly.

The product profiles describe the month-12 launch: OS Threat Pty Ltd, OS-Triage, OS-Scan, OS-Alert, and the platform. Competitor pages are extracts of vendor and product profiles. The comparisons mark a capability when the source page lists it. The use cases score each persona on two questions: who will install the tool, and who will use it regularly.

| Folder | What it holds |
| --- | --- |
| [os_threat_profile](https://github.com/os-threat/competitors_and_use_cases/tree/main/os_threat_profile) | Company profile and the four product profiles |
| [competitor_profiles](https://github.com/os-threat/competitors_and_use_cases/tree/main/competitor_profiles) | Main competitor products (`00`), OpenCTI competitors (`01`), and companies (`02`) |
| [huntress](https://github.com/os-threat/competitors_and_use_cases/tree/main/huntress) | Niche competitor: Huntress company, products, and the comparison |
| [competitive_analysis](https://github.com/os-threat/competitors_and_use_cases/tree/main/competitive_analysis) | Portfolio comparisons and NIST CSF coverage |
| [use_cases](https://github.com/os-threat/competitors_and_use_cases/tree/main/use_cases) | Professional, education, and enterprise personas, plus the score summary |
| [presentations](https://github.com/os-threat/competitors_and_use_cases/tree/main/presentations) | The two briefings that summarise this library |

Start with the two presentations in the next section. Each slide that has a source document links to that file on GitHub. The sections after that list every file, in the same order as the briefings, with the title as the link.

## 2. Key presentations

These two decks are the summaries. They are linked through to the source documents indexed below.

### Product and competitive analysis

[OS Threat Product & Competitive Analysis v1](https://github.com/os-threat/competitors_and_use_cases/blob/main/presentations/OS%20Threat%20Product%20%26%20Competitive%20Analysis%20v1.pptx)

Thirty slides. Capability is marked as present or absent. There is no 0–5 score.

| Deck section | Source documents on this page |
| --- | --- |
| OS Threat profile | [Profile of OS Threat and products](#3-profile-of-os-threat-and-products) |
| Main competitors, OpenCTI and its add-ons, plus niche competitors | [Profile of main and niche competitors](#4-profile-of-main-and-niche-competitors) |
| Comparison with Filigran, niche competitors, and OpenCTI competitors | [OpenCTI competitors](#5-profile-of-opencti-competitors), [companies](#6-profile-of-companies), and [competitive analysis](#7-competitive-analysis) |
| Summary and conclusions | [OS Threat vs Filigran](#7-competitive-analysis) and [OS Threat vs all competitors](#7-competitive-analysis) |
| Appendix A, OS Threat vs Huntress | [Huntress profiles](#4-profile-of-main-and-niche-competitors) and [OS Threat vs Huntress](#7-competitive-analysis) |
| Appendix B, NIST category reference | [NIST CSF coverage](#7-competitive-analysis) |

### Use case analysis

[OS Threat Use Case Analysis v1](https://github.com/os-threat/competitors_and_use_cases/blob/main/presentations/OS%20Threat%20Use%20Case%20Analysis%20v1.pptx)

Thirty-eight slides. Three categories: thirteen professional personas, four education personas, and six enterprise personas. Each scored persona has a will-install score and a will-use score.

| Deck section | Source documents on this page |
| --- | --- |
| Professionals | [Cybersecurity professionals](#8-cybersecurity-professionals) |
| Education | [Cybersecurity educators](#9-cybersecurity-educators) |
| Enterprises | [Enterprises](#10-enterprises) |
| Summary and conclusions | [Summary and conclusions](#11-summary-and-conclusions) |

## 3. Profile of OS Threat and products

Month-12 launch profiles. The company page rolls the four product profiles into one identity: OS Threat Pty Ltd, Sydney, 5 staff, pre-funding. The software is open source. It installs on Mac, Linux, and Windows.

- [OS Threat Pty Ltd](https://github.com/os-threat/competitors_and_use_cases/blob/main/os_threat_profile/OS-Threat-Pty-Ltd.md) — Company rollup. Three native apps, the platform, and the NIST categories the portfolio lists.
- [OS-Triage](https://github.com/os-threat/competitors_and_use_cases/blob/main/os_threat_profile/OS-Triage.md) — Native STIX application for incidents and sightings, including reporting to a national authority or a sharing community.
- [OS-Scan](https://github.com/os-threat/competitors_and_use_cases/blob/main/os_threat_profile/OS-Scan.md) — Native scanning and OSINT application. Sequences of CLI apps, OSINT APIs, and Caldera write one semantic graph.
- [OS-Alert](https://github.com/os-threat/competitors_and_use_cases/blob/main/os_threat_profile/OS-Alert.md) — Native OCSF summary-alert application. A summary alert from the SIEM starts an incident, a hunt, or a playbook.
- [OS Threat platform](https://github.com/os-threat/competitors_and_use_cases/blob/main/os_threat_profile/OS-Threat-platform.md) — Electron integration platform that hosts the native apps and the third-party services in one install.

## 4. Profile of main and niche competitors

### Main competitor products

The products set beside OS Threat in the main comparison: Filigran's three products, Intel 471 Attack Surface Protection, and Maltego Graph.

- [OpenCTI](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/00_Competitor_Product_OpenCTI.md) — Filigran STIX knowledge graph for threat intelligence, case management, and sharing.
- [OpenBAS](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/00_Competitor_Product_OpenBAS.md) — Filigran breach-and-attack simulation, including scenario construction and the training loop.
- [OpenERM](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/00_Competitor_Product_OpenERM.md) — Filigran automated risk evaluation.
- [Attack Surface Protection](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/00_Competitor_Product_Attack_Surface_Protection.md) — Intel 471 discovery of internet-facing assets, enriched with threat intelligence.
- [Maltego Graph](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/00_Competitor_Product_Maltego.md) — Investigation graph. Transforms pull entities from the surface, deep, and dark web.

### Niche competitor: Huntress

Huntress is a managed security platform: a 24/7 SOC behind EDR, identity threat detection, SIEM, and security awareness training. The comparison treats it as a separate market from the open-source analyst platform. The company profile is with the [other companies](#6-profile-of-companies). The comparison is in [competitive analysis](#7-competitive-analysis).

- [Huntress Portal](https://github.com/os-threat/competitors_and_use_cases/blob/main/huntress/03_Huntress_Portal.md) — One dashboard for the managed service, covering endpoints, email, and employees.
- [Huntress Managed EDR](https://github.com/os-threat/competitors_and_use_cases/blob/main/huntress/03_Huntress_Managed_EDR.md) — Endpoint detection and response with a 24/7 SOC, an agent, and incident response.
- [Huntress Managed SIEM](https://github.com/os-threat/competitors_and_use_cases/blob/main/huntress/03_Huntress-Managed_SIEM.md) — Logs collected by the Huntress agent or syslog, stored and watched by the SOC.

## 5. Profile of OpenCTI competitors

Products profiled as competitors to OpenCTI. Company pages for the same vendors are in the [next section](#6-profile-of-companies).

- [Flashpoint Ignite](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/01_Competitor_to_OpenCTI_Flashpoint_Ignite.md) — Flashpoint intelligence product. The extract has no feature list and no NIST section.
- [CTI](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/01_Competitor_to_OpenCTI_GateWatcher_CTI.md) — GateWatcher CTI.
- [Net Witness Orchestrator](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/01_Competitor_to_OpenCTI_NetWitness_Orechestrator.md) — NetWitness orchestration product. The filename keeps the source spelling `Orechestrator`.
- [Converged Security Operations Console](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/01_Competitor_to_OpenCTI_Converged_SOC.md) — Ontic console for converged security operations.
- [TITAN](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/01_Competitor_to_OpenCTI_TITAN.md) — Intel 471 TITAN intelligence product.

## 6. Profile of companies

Vendor pages. Product pages for the same companies are in [main competitors](#4-profile-of-main-and-niche-competitors) and [OpenCTI competitors](#5-profile-of-opencti-competitors).

- [Filigran](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/02_Competitor_Vendors_Filigran.md) — Vendor behind OpenCTI, OpenBAS, and OpenERM.
- [Intel 471](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/02_Competitor_Vendors_Intel_471.md) — Vendor behind Attack Surface Protection and TITAN.
- [GateWatcher](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/02_Competitor_vendors_GateWatcher.md) — Vendor behind GateWatcher CTI.
- [NetWitness](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/02_Competitor_Vendors_NetWitness.md) — Vendor behind NetWitness Orchestrator.
- [Ontic](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/02_Competitor_Vendors_Ontic.md) — Vendor behind the Converged Security Operations Console.
- [Flashpoint](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/02_Competitor_Vendors_Flashpoint.md) — Vendor behind Flashpoint Ignite. The vendor extract has no NIST section.
- [Maltego Technologies](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitor_profiles/02_Competitor_Vendor_Maltegor_Technologies.md) — Vendor behind Maltego Graph. The filename keeps the source spelling `Maltegor`.
- [Huntress](https://github.com/os-threat/competitors_and_use_cases/blob/main/huntress/03_Huntress.md) — Managed security company. About 1,100 staff. Products are the [Huntress portal, Managed EDR, and Managed SIEM](#4-profile-of-main-and-niche-competitors).

## 7. Competitive analysis

A **yes** in these comparisons means the source page lists the capability. An empty cell means it does not. There is no 0–5 score.

- [OS Threat vs Filigran](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitive_analysis/OS-Threat-vs-Filigran.md) — Month-12 OS Threat portfolio against OpenCTI, OpenBAS, and OpenERM. Eight NIST CSF categories against Filigran's nine.
- [OS Threat vs all competitors](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitive_analysis/OS-Threat-vs-All-Competitors.md) — The same portfolio against Filigran and every other company and product in the set, by NIST category and by job.
- [OS Threat vs Huntress](https://github.com/os-threat/competitors_and_use_cases/blob/main/huntress/03_OS_Threat_vs_Huntress.md) — Investor comparison with the managed security platform. Shared NIST categories, different jobs.
- [NIST CSF coverage](https://github.com/os-threat/competitors_and_use_cases/blob/main/competitive_analysis/OS-Threat-NIST-coverage.md) — Category coverage for the month-12 portfolio against the competitor extracts. The reference grid for the comparisons above.

## 8. Cybersecurity professionals

Thirteen personas. Each person works on a Mac, Linux, or Windows laptop. Install and use scores are read in the [summary](#11-summary-and-conclusions).

- [CP-000: Use cases for cybersecurity professionals](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-000-use_case_intro_and_overview_for_cybersecurity_professionals.md) — Overview of the thirteen personas and what each already uses.
- [CP-001: Malware analysts](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-001-malware-analysts.md) — Company analyst who builds one STIX fingerprint from capa, CAPE v2, and Ghidra.
- [CP-002: Pen testers](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-002-pen-testers.md) — Authorised tester who gives OS-Scan a start, such as a domain, and takes a narrative from the graph.
- [CP-003: Cybersecurity researchers](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-003-cybersecurity-researchers.md) — Researcher whose week crosses malware, a pen test, alerts, a scanner, a fingerprint, a playbook, and a STIX report.
- [CP-004: Threat hunters](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-004-threat-hunters.md) — Starts from threat intelligence, then checks detection, the attack surface, and the SIEM.
- [CP-005: Forensic analysts](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-005-forensic-analysts.md) — Brings log and disk findings into a step-by-step STIX incident report.
- [CP-006: Computer security incident response teams](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-006-csirts.md) — CSIRT member supporting more than one company, with each company's incidents kept separate.
- [CP-007: Incident responders](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-007-incident-responders.md) — Fights incidents for one enterprise, beside that enterprise's own tracker.
- [CP-008: Managed service providers](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-008-managed-service-providers.md) — Second-level responder holding several customers on one laptop.
- [CP-009: Security consultants](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-009-security-consultants.md) — Opens the component the engagement needs, across several customers.
- [CP-010: SOC personnel](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-010-soc-personnel.md) — Starts the next job from an OCSF summary on top of the commercial stack.
- [CP-011: Cybersecurity analysts](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-011-cybersecurity-analysts.md) — One employer. The week moves across scan, malware, hunt, playbook, posture, and incident.
- [CP-012: Information-sharing community](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-012-information-sharing-community.md) — Turns local work into a STIX record the community can take, sent by TAXII and by MISP.
- [CP-013: Standards-group participants](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CP-013-standards-group-participants.md) — Works with OASIS or MITRE standards and shows them in one install.

## 9. Cybersecurity educators

Four personas. Lecturers and students are people. The university or college, as an organisation, is [ENT-001](#10-enterprises). The SANS Institute, as an organisation, is [ENT-002](#10-enterprises).

- [CE-000: Use cases for cybersecurity education](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CE-000-use_case_intro_and_overview_for_cybersecurity_education.md) — Overview of the four education personas.
- [CE-001: University and college lecturers](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CE-001-university-lecturers.md) — Teaches from one open-source install that students can open themselves.
- [CE-002: University and college students](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CE-002-university-students.md) — Student who practices the standards in the same install the lecturer uses.
- [CE-003: SANS Institute lecturers](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CE-003-sans-lecturers.md) — Teaches practitioners. The certificate stays with the Institute.
- [CE-004: SANS Institute students](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/CE-004-sans-students.md) — Attends professional training and practices the standards the way working experts practice.

## 10. Enterprises

Six personas. [ENT-001](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/ENT-001-universities-and-colleges.md) and [ENT-002](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/ENT-002-sans-institute.md) speak as the organisation. ENT-003 through ENT-006 speak as the small group of key people who already use, support, or fund the work with the enterprise's resources.

- [ENT-000: Use cases for enterprises](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/ENT-000-use_case_intro_and_overview_for_enterprises.md) — Overview of the six enterprise personas.
- [ENT-001: Universities and colleges](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/ENT-001-universities-and-colleges.md) — The organisation. Academic staff teach the standards. The lecturer is [CE-001](#9-cybersecurity-educators). The student is [CE-002](#9-cybersecurity-educators).
- [ENT-002: SANS Institute](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/ENT-002-sans-institute.md) — The organisation. Professional training and the certifications the Institute seeks.
- [ENT-003: Enterprises that invest in standards or open source](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/ENT-003-standards-and-open-source-backers.md) — Key people inside a company who already use, support, or fund OASIS, MITRE, or an open-source project.
- [ENT-004: Critical-industry enterprises in the Five Eyes countries](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/ENT-004-five-eyes-critical-industry.md) — Critical-industry reporting in the Five Eyes countries.
- [ENT-005: MITRE](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/ENT-005-mitre.md) — Key people at MITRE who support the MITRE frameworks with MITRE's resources.
- [ENT-006: OASIS](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/ENT-006-oasis.md) — Key people at OASIS who support the OASIS standards with OASIS's resources.

## 11. Summary and conclusions

- [Use case summary and conclusions](https://github.com/os-threat/competitors_and_use_cases/blob/main/use_cases/use_case_summary_and_conclusions.md) — Reads the will-install and will-use scores already on each draft. Ranks every scored persona, then the professional, education, and enterprise groups, then the full set.

The product briefing's own summary and SWOT sit in [OS Threat Product & Competitive Analysis v1](#2-key-presentations), with the supporting comparisons in [competitive analysis](#7-competitive-analysis).
