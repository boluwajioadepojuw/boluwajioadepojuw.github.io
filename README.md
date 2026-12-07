# Boluwaji Oluwaseyi Adepoju

Cybersecurity student building a home SOC end to end. The six repositories
below are related, with explicit connection levels:

- **real link**: SigScope runs as the Sigma gate in SOCAtelier CI
- **real link**: the SOCAtelier Splunk replay dataset feeds SplunkHarbor
- **staged link**: DomainSieve rules are validated and staged manually into the lab gateway
- **standalone**: IocVerdict and ArpSieve are not ingested into the case queue

Live portfolio: <https://boluwajioadepojuw.github.io/>

## The stack

| Repo | What it is | CI |
| --- | --- | --- |
| [SOCAtelier](https://github.com/boluwajioadepojuw/SOCAtelier) | Home SOC lab: Elastic + Suricata + Sysmon, Lynx console (FastAPI + React), 97 detection rules, ticket-first workflow, 8-ticket pack, 14 investigation reports | [![CI](https://github.com/boluwajioadepojuw/SOCAtelier/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/SOCAtelier/actions/workflows/ci.yml) |
| [SigScope](https://github.com/boluwajioadepojuw/SigScope) | Sigma-to-ATT&CK coverage gate that fails CI when coverage drops; Navigator layer export | [![CI](https://github.com/boluwajioadepojuw/SigScope/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/SigScope/actions/workflows/ci.yml) |
| [SplunkHarbor](https://github.com/boluwajioadepojuw/SplunkHarbor) | Splunk lab: ingestion, index routing, six scheduled SPL detections with webhook alerting | [![CI](https://github.com/boluwajioadepojuw/SplunkHarbor/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/SplunkHarbor/actions/workflows/ci.yml) |
| [IocVerdict](https://github.com/boluwajioadepojuw/IocVerdict) | Standalone IOC enrichment console: six free sources, 0-100 scoring, MITRE mapping | [![CI](https://github.com/boluwajioadepojuw/IocVerdict/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/IocVerdict/actions/workflows/ci.yml) |
| [DomainSieve](https://github.com/boluwajioadepojuw/DomainSieve) | NRD feed to Suricata rules; staged manually into the lab gateway, not automatic | [![CI](https://github.com/boluwajioadepojuw/DomainSieve/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/DomainSieve/actions/workflows/ci.yml) |
| [ArpSieve](https://github.com/boluwajioadepojuw/ArpSieve) | Standalone ARP spoofing detector, live and pcap; not ingested into the case queue | [![CI](https://github.com/boluwajioadepojuw/ArpSieve/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/ArpSieve/actions/workflows/ci.yml) |

## The L1 loop

```mermaid
flowchart LR
    A[SigScope<br/>Sigma coverage gate] -->|CI gate| B[SOCAtelier<br/>SOC lab + Lynx console]
    B -->|Splunk replay dataset| C[SplunkHarbor<br/>second SIEM]
    B --> D[14 investigation reports]
    F[DomainSieve<br/>NRD to Suricata rules] -.->|staged rules, manual| B
    E[IocVerdict<br/>standalone enrichment]
    G[ArpSieve<br/>standalone ARP detection]
```

Solid arrows are real automated links. The dotted arrow is a manual staging
step. IocVerdict and ArpSieve are standalone and not in the case flow.

## Verified against live data

Not just built - run. Every project has a dated live-run writeup in its
repo:

- [Splunk replay](https://github.com/boluwajioadepojuw/SOCAtelier/blob/main/datasets/splunk-replay/README.md) - real Mordor Windows captures through the live Splunk lab; all six scheduled detections fired in the clean lab run (28/11/2026, re-verified 07/12/2026)
- [IocVerdict live run](https://github.com/boluwajioadepojuw/IocVerdict/blob/main/docs/live-run-2026-10-01.md) - real Emotet/QakBot C2 IP and a live URLhaus malicious URL scored and MITRE-mapped
- [DomainSieve live run](https://github.com/boluwajioadepojuw/DomainSieve/blob/main/docs/live-run-2026-10-01.md) - today's NRD feed: 1,157 domains, 2 real typosquats caught, 6 Suricata rules

## Working principles

- Every lab run is a controlled simulation. The Linux cases and the October
  win-soc-01 cases are live-lab captures; the six June Windows cases came from
  a live Atomic Red Team run but their shipped evidence is archived replay.
  CASE-011 and CASE-013 have raw process/NDR documents; CASE-010 and CASE-012
  are behaviour-only/partial.
- Core triage and deterministic summaries work offline; the optional
  briefing/copilot endpoints use a local Ollama model and are advisory only.
- Detection as code: CI gates rule coverage, lint and build the console,
  and validates the Splunk configs before anything merges.
