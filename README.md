<div align="center">

# MIRAGE

### A self-defending hybrid network that traps attackers in a fake copy of itself

*Network deception via BGP FlowSpec · Post-quantum site-to-site backbone · RPKI-validated routing*

`Networking` · `Cloud` · `Security` · `Infrastructure as Code`

> 🚧 **Project status: in progress — week 1 of 12.** This document describes the target architecture and design. Measured results will be published in the [Results](#11-results) section as each component is delivered.

</div>

---

## Table of contents

1. [Executive summary](#1-executive-summary)
2. [The problem](#2-the-problem)
3. [The idea: deception instead of blocking](#3-the-idea-deception-instead-of-blocking)
4. [System architecture](#4-system-architecture)
5. [Pillar A — The Mirage: a network deception engine](#5-pillar-a--the-mirage-a-network-deception-engine)
6. [Pillar B — A quantum-safe backbone](#6-pillar-b--a-quantum-safe-backbone)
7. [Pillar C — Trusted routing with RPKI](#7-pillar-c--trusted-routing-with-rpki)
8. [Detection and observability](#8-detection-and-observability)
9. [Engineering practices](#9-engineering-practices)
10. [Technology stack](#10-technology-stack)
11. [Results](#11-results)
12. [Design trade-offs and known limitations](#12-design-trade-offs-and-known-limitations)
13. [Roadmap](#13-roadmap)
14. [Repository layout](#14-repository-layout)
15. [Team](#15-team)
16. [Legal and ethical notice](#16-legal-and-ethical-notice)
17. [References](#17-references)

---

## 1. Executive summary

MIRAGE emulates a small enterprise — **two branch sites and a cloud hub, each a separate BGP autonomous system** — and defends it with an approach rarely seen outside research labs and commercial deception platforms: **when an intruder is detected, the network silently re-routes them into a high-fidelity decoy of itself.**

The decoy (the *mirage*) is generated automatically from the network's source of truth, reuses the same IP addresses and hostnames as the production site, and is seeded with honeytokens. The attacker keeps working, unaware that every packet, command and process is now being recorded. Their behaviour is mapped to MITRE ATT&CK and fed back into the detection pipeline as new, CI-tested rules.

Around this core, MIRAGE hardens the network itself against two threats that dominate current industry and standards work:

- **Harvest-now, decrypt-later** — inter-site tunnels use a **hybrid classical / post-quantum key exchange** (WireGuard + Rosenpass), and a scanner builds a **Cryptographic Bill of Materials (CBOM)** from live traffic to measure post-quantum readiness.
- **BGP prefix hijacking** — every router performs **RPKI route-origin validation**, and a hostile autonomous system is used to prove that forged announcements are rejected.

Everything is defined as code, validated before deployment, and reproducible from a single repository.

## 2. The problem

Conventional perimeter defence follows a *detect → block* model. It has three structural weaknesses:

| Weakness | Consequence |
|---|---|
| **Blocking is a signal.** | The attacker learns they have been detected and pivots: new source IP, new technique, slower tempo. The defender loses visibility exactly when the adversary becomes most careful. |
| **Blocking yields little intelligence.** | A dropped connection reveals almost nothing about the adversary's objectives, tooling or tradecraft. |
| **Detections age.** | Rule sets are written from public threat intelligence, not from what is actually targeting *this* network. |

At the same time, the infrastructure being defended carries less visible risks: VPN key exchanges based on elliptic curves that a future cryptographically relevant quantum computer could break retroactively, and an inter-domain routing system in which any network can, by default, announce address space it does not own.

## 3. The idea: deception instead of blocking

MIRAGE implements **adversary engagement**, the discipline formalised by [MITRE Engage](https://engage.mitre.org/). Rather than ejecting an intruder, the defender *controls the environment the intruder operates in*:

- **Time** — every minute spent in the decoy is a minute not spent on real assets.
- **Intelligence** — the defender observes the full kill chain: reconnaissance, credential access, lateral movement, collection.
- **Certainty** — honeytokens have no legitimate use. Any use of one is a high-confidence, near-zero-false-positive indicator of compromise.
- **Adaptation** — captured techniques are converted into detections specific to this environment.

The novel element is **how the redirection happens**. Prior work on redirecting attackers to honeypots relies mostly on SDN/OpenFlow controllers. MIRAGE uses **BGP FlowSpec** — a standard routing-protocol mechanism that ISPs use to distribute DDoS-mitigation rules — repurposed as a *deception switch*. The redirect is therefore expressed in the same control plane that already runs the network, rather than in a separate overlay.

## 4. System architecture

```mermaid
flowchart TB
    subgraph CLOUD["☁️ Cloud hub — AS65000 (provisioned with OpenTofu)"]
        direction TB
        HUB["Hub router<br/>FRRouting"]
        FS["FlowSpec controller<br/>GoBGP + /engage API"]
        RPKI["RPKI validator<br/>Routinator / StayRTR"]
        DECOY["Decoy twin of Site A<br/>honeytokens · Tetragon · pcap"]
    end

    subgraph A["🏢 Site A — AS65001 (Partner 1's laptop)"]
        direction TB
        EA["Edge router<br/>FRR · FlowSpec receiver"]
        SRV["Production servers<br/>users / servers / mgmt VLANs"]
        IDS["Network sensors<br/>Suricata + Zeek"]
    end

    subgraph B["🏢 Site B — AS65002 (Partner 2's laptop)"]
        direction TB
        EB["Edge router<br/>FRR"]
        SOC["Security operations<br/>Wazuh · Shuffle · Grafana"]
        RED["Adversary emulation<br/>Caldera · Rogue AS65666"]
    end

    EA <== "WireGuard + Rosenpass" ==> HUB
    EB <== "WireGuard + Rosenpass" ==> HUB
    RPKI -. "RTR (RFC 8210)" .-> HUB
    RPKI -. RTR .-> EA
    RPKI -. RTR .-> EB
    SRV --- EA
    IDS -- "alerts / logs" --> SOC
    SOC -- "POST /engage" --> FS
    FS -- "FlowSpec NLRI over iBGP/eBGP" --> EA
    EA -. "redirected attacker traffic" .-> DECOY
```

### Topology

| Component | AS | Hosted on | Role |
|---|---|---|---|
| **Cloud hub** | 65000 | Cloud VM (Oracle Cloud / AWS) | Transit between sites, FlowSpec controller, RPKI validator, decoy twin |
| **Site A** | 65001 | Partner 1's laptop | The "production" site under attack; segmented into user, server and management VLANs |
| **Site B** | 65002 | Partner 2's laptop | Security operations centre and adversary-emulation tooling |
| **Rogue AS** | 65666 | Container | Hostile network used to test hijack resistance |

Each site runs **OSPF internally** and **eBGP towards the hub**. All network functions run as containers orchestrated by **Containerlab**, and all topology, addressing and device data originate from **NetBox**, which acts as the single source of truth. Router configurations are rendered from Jinja2 templates and validated by **Batfish** before they are applied.

## 5. Pillar A — The Mirage: a network deception engine

### 5.1 The engagement loop

```mermaid
flowchart LR
    D["1 · Detect<br/>Suricata · Zeek · Wazuh"] --> C["2 · Decide<br/>Shuffle: BLOCK or ENGAGE"]
    C --> R["3 · Redirect<br/>GoBGP → FlowSpec → edge router"]
    R --> V["4 · Deceive<br/>decoy twin + honeytokens"]
    V --> O["5 · Record<br/>Tetragon · shell logs · pcap → ATT&CK"]
    O --> L["6 · Learn<br/>new rule → pull request → CI"]
    L -.-> D
```

### 5.2 Detect

Site A's traffic is mirrored to **Suricata** (signature and protocol-anomaly detection) and **Zeek** (protocol-aware connection and transaction logging). Both feed **Wazuh**, which correlates events and raises alerts. Initial detection content targets the early phases of an intrusion, where redirection is most effective:

- Host and service discovery — ATT&CK **T1046** *Network Service Discovery*
- Credential brute force against SSH and web services — **T1110** *Brute Force*
- Lateral movement attempts between VLANs — **TA0008** *Lateral Movement*

### 5.3 Decide

A **Shuffle** (SOAR) workflow receives each qualifying Wazuh alert and chooses between two responses:

| Decision | When | Action |
|---|---|---|
| **ENGAGE** | Pre-exploitation stage (recon, brute force), source not on an allow-list, decoy capacity available, source not already engaged | Call the `/engage` API to redirect the source into the decoy |
| **BLOCK** | Active exploitation of a production host, established session already in progress, decoy unavailable, or policy requires containment | Drop traffic at the edge |

Every decision is logged with the triggering rule, enabling later review of how the policy behaved.

### 5.4 Redirect — BGP FlowSpec as a deception switch

**BGP FlowSpec** ([RFC 8955](https://www.rfc-editor.org/rfc/rfc8955)) extends BGP with a new address family whose "routes" are not destinations but **traffic-matching rules** (source/destination prefix, protocol, ports, etc.) paired with **actions** encoded as extended communities — rate-limit, drop, or redirect.

MIRAGE uses the redirect action to steer an engaged attacker's traffic into the decoy:

1. Shuffle calls the controller's API:
   ```http
   POST /engage
   {"src_ip": "10.9.9.9", "ttl_seconds": 1800, "reason": "wazuh-rule-100210"}

   → 200 {"rule_id": "eng-42", "expires_at": "..."}
   ```
2. The controller (**GoBGP**) originates a FlowSpec rule: *match source `10.9.9.9/32` → redirect* towards the decoy path.
3. The rule propagates over BGP to Site A's edge router. **FRRouting can receive and install FlowSpec rules but cannot originate them**, which is why a dedicated controller is required. On Linux, FRR translates received rules into policy-based routing (`ip rule` plus ipset/iptables marks).
4. From that moment, the attacker's packets are forwarded to the decoy instead of the production servers.
5. Each rule carries a **TTL**; the controller withdraws it automatically on expiry, or early via `DELETE /engage/{rule_id}`. `GET /engage` lists active engagements for dashboards.

**Fallback.** If FlowSpec redirection proves unreliable in the lab, the same `/engage` contract is implemented with Ansible-pushed policy-routing rules. The rest of the system is unaffected — the API is the abstraction boundary.

### 5.5 Deceive — the decoy twin

The decoy is not a generic honeypot. It is a **reduced clone of Site A**, generated automatically from NetBox by a *decoy factory*:

- **Identity fidelity** — same IP addresses, hostnames, open services and banners as the real hosts the attacker was probing, so the redirection produces no visible discontinuity.
- **Content fidelity** — plausible but fake data: documents, configuration files, database rows.
- **Honeytokens** — fake credentials, API keys, SSH keys and documents planted where an attacker would look. Each is unique and traceable, so any later use identifies exactly which token leaked and from which engagement.
- **Small footprint** — 3 to 5 containers, created on demand, so the decoy fits the cloud free tier.

**Isolation is a hard requirement.** The decoy has **no route to the internet and no route back to the production sites**: default-deny egress, enforced at the network level and verified by an automated test in CI on every change. A deception environment that leaks is a liability, not a defence.

### 5.6 Record

Inside the decoy, every observable action is captured:

| Source | What it captures |
|---|---|
| **Tetragon** (eBPF) | Process executions, file access and network calls at kernel level, without agents the attacker could detect inside the container |
| **Shell logging** | Full command history of every interactive session |
| **Packet capture** | Complete pcap of the engagement for forensic replay |
| **Zeek** | Structured protocol logs (connections, DNS, HTTP, SSH, TLS) |

Captured events are normalised and **mapped to MITRE ATT&CK techniques**, and engagement activities are tagged with the corresponding **MITRE Engage** activities.

### 5.7 Learn — closing the loop

Attacker behaviour observed in the decoy is turned into new detection content:

1. Decoy logs are analysed and mapped to ATT&CK.
2. A candidate **Suricata or Wazuh rule** is generated for techniques not yet covered.
3. The rule is opened automatically as a **GitHub pull request**.
4. CI replays recorded traffic against the rule to confirm it fires on the malicious sample and stays silent on a benign baseline.
5. **A human reviewer approves or rejects the rule.** Automation proposes; humans decide.

The result is a detection set that improves from what actually targets this network, with a measurable false-positive rate.

## 6. Pillar B — A quantum-safe backbone

### 6.1 The threat: harvest now, decrypt later

Classical key exchanges such as **X25519 (Curve25519)** and RSA rely on problems that a sufficiently large quantum computer could solve with Shor's algorithm. An adversary can record encrypted traffic **today** and decrypt it **once such a machine exists**. For data with a long confidentiality lifetime, the migration to **post-quantum cryptography (PQC)** is already overdue, which is why standards bodies and governments now publish PQC migration timelines.

### 6.2 Hybrid post-quantum tunnels: WireGuard + Rosenpass

All site-to-hub links use **WireGuard**, extended with **[Rosenpass](https://rosenpass.eu/)**:

- WireGuard performs its normal **X25519** handshake.
- Rosenpass runs alongside it, performing a **post-quantum key exchange** (built on the Classic McEliece and ML-KEM/Kyber key-encapsulation mechanisms).
- Rosenpass injects the resulting secret into WireGuard's **pre-shared key** slot and **rotates it roughly every two minutes**.

The session keys therefore depend on **both** the classical and the post-quantum exchange. This **hybrid** construction remains secure as long as *either* primitive remains unbroken — protecting against a future quantum adversary today, without betting everything on newer algorithms that have had less cryptanalysis.

### 6.3 Measuring the cost

Security that is not measured cannot be justified. Each tunnel is benchmarked **with and without Rosenpass**:

| Metric | Tooling |
|---|---|
| Throughput | `iperf3` (TCP and UDP) |
| Latency and jitter | `ping`, repeated runs |
| CPU overhead | Per-process CPU sampling during load |
| Handshake / rekey behaviour | Rosenpass logs and timing |

### 6.4 The quantum-readiness radar (CBOM)

Organisations cannot migrate cryptography they have not inventoried. MIRAGE builds an inventory **automatically from live traffic**:

```mermaid
flowchart LR
    Z["Zeek<br/>ssl.log · ssh.log"] --> P["Python service<br/>parse handshakes"]
    P --> C["CBOM<br/>CycloneDX format"]
    C --> G["Grafana<br/>readiness score per host"]
```

- **Zeek** passively records TLS and SSH handshake parameters: protocol versions, cipher suites, key-exchange groups, certificate and host-key algorithms.
- A **Python service** aggregates these per host and service.
- The result is emitted as a **CycloneDX Cryptographic Bill of Materials**, the standard format for cryptographic asset inventories.
- Each host receives a **post-quantum readiness score** — for example, a TLS 1.3 session negotiating a hybrid ML-KEM key-exchange group rates as *ready*, while RSA key exchange or legacy TLS rates as *vulnerable* — displayed in Grafana alongside the Rosenpass-protected tunnels.

## 7. Pillar C — Trusted routing with RPKI

### 7.1 The threat: BGP hijacking

BGP has no built-in way to verify that the network announcing a prefix is entitled to it. In a **prefix hijack**, a network announces address space it does not own and attracts the traffic. In a **sub-prefix hijack**, it announces a *more specific* prefix (for example a `/24` inside a legitimate `/16`), which wins by longest-prefix match even where the legitimate route is present.

### 7.2 The defence: route-origin validation

The **Resource Public Key Infrastructure (RPKI)** lets address holders publish signed **Route Origin Authorisations (ROAs)** stating which AS may originate a prefix, and up to which maximum length.

In MIRAGE:

1. A local **RPKI validator** (Routinator or StayRTR) holds lab ROAs — for example, *`10.1.0.0/16` may be originated by AS65001, max length /16*.
2. The validator serves the validated data to **every FRR router** using the **RPKI-to-Router protocol** ([RFC 8210](https://www.rfc-editor.org/rfc/rfc8210)).
3. Each router classifies every received route as **VALID**, **INVALID** or **NOT FOUND**, and route policy **drops INVALID routes**.

### 7.3 Proving it: the rogue AS

A hostile container, **AS65666**, attempts:

- an **exact-prefix hijack** of Site A's range — rejected as INVALID (wrong origin AS);
- a **sub-prefix hijack** — rejected as INVALID (exceeds the ROA's maximum length).

Each rejection raises an alert in Wazuh and appears on a Grafana panel, with the time from announcement to detection.

## 8. Detection and observability

| Layer | Tools | Purpose |
|---|---|---|
| Network sensors | Suricata, Zeek | Signature detection and protocol logging on mirrored Site A traffic |
| SIEM | Wazuh | Log collection, correlation and alerting across sensors, routers and hosts |
| SOAR | Shuffle | Automated block-or-engage decisions |
| Runtime security | Tetragon | eBPF-based process and file visibility inside the decoy |
| Metrics | Prometheus | Router, tunnel and system metrics |
| Logs | Loki | Router and BGP logs |
| Dashboards | Grafana | Network health, active engagements, RPKI status, PQ readiness |
| Adversary emulation | MITRE Caldera, Atomic Red Team | Reproducible attacks to validate every detection |

A **detection catalogue** documents every rule as *rule → ATT&CK technique → test that triggers it → result*, so coverage is evidence-based rather than assumed.

## 9. Engineering practices

- **Infrastructure as code.** Cloud resources (OpenTofu), topology (Containerlab), network data (NetBox), router configuration (Jinja2 + Ansible/Nornir) and detections all live in this repository.
- **Single source of truth.** NetBox drives both the production sites and the decoy factory, so the decoy can never drift from the network it imitates.
- **Pre-change validation.** Batfish analyses rendered configurations — reachability, routing policy, ACLs — before anything is deployed.
- **Policy as code for the cloud.** Checkov scans OpenTofu code for misconfigurations in CI.
- **Supply-chain hygiene.** Every GitHub Action and pre-commit hook is **pinned to a full commit SHA**, not a mutable tag. Secrets are blocked at commit time by **gitleaks**.
- **Four-eyes principle.** `main` is protected; every change goes through a pull request reviewed by the other partner, enforced with CODEOWNERS.
- **Decision records.** Significant design choices are documented as ADRs in [`docs/adr/`](docs/adr/).

## 10. Technology stack

| Domain | Technology | Role in MIRAGE |
|---|---|---|
| **Network emulation** | Containerlab | Builds site topologies from declarative YAML |
| **Routing** | FRRouting (FRR) | OSPF within sites, eBGP between ASes, FlowSpec reception, RPKI validation |
| **Source of truth** | NetBox | IPAM, devices, VLANs; input to config generation and decoy factory |
| **Automation** | Ansible, Nornir, Jinja2 | Configuration rendering and deployment |
| **Network validation** | Batfish | Static analysis of configurations before deployment |
| **Deception control** | GoBGP / ExaBGP | FlowSpec controller behind the `/engage` API |
| **Deception assets** | Decoy twin, honeytokens | Clone of Site A seeded with traceable fake credentials and data |
| **Post-quantum VPN** | WireGuard + Rosenpass | Hybrid classical/PQ key exchange on all inter-site links |
| **Crypto inventory** | Python, CycloneDX CBOM | Cryptographic asset inventory and readiness scoring |
| **Routing security** | Routinator / StayRTR | RPKI validator serving all routers over RTR |
| **Cloud** | OpenTofu on Oracle Cloud / AWS | Hub network, firewall rules and VM as code |
| **Cloud security** | Checkov | IaC misconfiguration scanning |
| **Network detection** | Suricata, Zeek | IDS and network security monitoring |
| **SIEM / SOAR** | Wazuh, Shuffle | Alerting and automated response |
| **Runtime security** | Tetragon | eBPF observability inside the decoy |
| **Adversary emulation** | MITRE Caldera, Atomic Red Team | Realistic, repeatable attack simulation |
| **Monitoring** | Prometheus, Loki, Grafana | Metrics, logs and dashboards |
| **CI / hygiene** | GitHub Actions, pre-commit, gitleaks | Automated tests, SHA-pinned actions, secret scanning |

**Languages:** Python · YAML · HCL · Jinja2 · Bash

## 11. Results

*To be completed with measured values as components are delivered.*

| Metric | Why it matters | Result |
|---|---|---|
| Time from first malicious packet to redirect | Reaction speed of the deception pipeline | TBD |
| Attacker dwell time in decoy · techniques captured | Value of engagement over blocking | TBD |
| Rules generated from decoy data · false-positive rate | Effectiveness of the learning loop | TBD |
| Rosenpass overhead vs plain WireGuard | Real cost of post-quantum protection | TBD |
| Hijack attempts rejected · time to detect | Effectiveness of RPKI validation | TBD |
| Share of hosts post-quantum ready | Output of the CBOM radar | TBD |
| Cloud cost per month (target: $0–5) | Engineering within a budget | TBD |

## 12. Design trade-offs and known limitations

Being explicit about what a system does *not* do is part of designing it well.

- **Redirecting live sessions breaks them.** Moving an established TCP session to a different host resets it, which would alert the attacker. MIRAGE therefore engages **at the reconnaissance and brute-force stage**, before meaningful sessions exist. Attackers already holding a session on a production host are blocked, not engaged.
- **Decoy fidelity is finite.** A determined, skilled adversary may eventually fingerprint the decoy (timing, missing users, sparse history). The goal is to maximise the cost and time of discovery, not to be undetectable forever.
- **Origin validation is not path validation.** RPKI ROV verifies *who originates* a prefix, not the AS path. A forged-origin path attack is outside its scope; that is addressed by complementary mechanisms such as ASPA and BGPsec, which are not implemented here.
- **Passive CBOM coverage is partial.** The radar only sees cryptography that crosses the monitored links. Encrypted-at-rest data, internal library usage and unobserved services require complementary static analysis.
- **Lab scale.** The environment runs on two laptops and one small cloud VM. Results demonstrate mechanisms and relative costs, not production-scale performance.

## 13. Roadmap

Weeks 1–9 form the **minimum viable project**; weeks 10–12 extend and package it.

- [ ] **W1** — Repository, branch protection, NetBox and Wazuh; FlowSpec redirect proof of concept (highest-risk item first)
- [ ] **W2–3** — Both sites generated from NetBox; OSPF and BGP; Batfish in CI
- [ ] **W3–4** — Cloud hub with OpenTofu; WireGuard + Rosenpass tunnels; benchmarks
- [ ] **W5** — RPKI validation on every router; rogue-AS hijack tests
- [ ] **W5–7** — Suricata, Zeek and Wazuh; detection rules and catalogue; dashboards
- [ ] **W7–9** — Decoy factory, `/engage` API, Shuffle workflow, isolation tests — **MVP**
- [ ] **W9–10** — Learning loop; CBOM quantum-readiness radar
- [ ] **W11** — Purple team: blind cross-attacks, Caldera and Atomic Red Team campaigns
- [ ] **W12** — Documentation, architecture diagrams, demo video, release v1.0

## 14. Repository layout

```
mirage/
├── .github/workflows/   # CI: lint, Batfish, Checkov, isolation tests, rule tests
├── docs/adr/            # Architecture decision records
├── netbox/              # Source-of-truth data and import scripts
├── lab/                 # Containerlab topologies
├── network/             # FRR templates, Ansible / Nornir automation
├── cloud/               # OpenTofu modules for the cloud hub
├── security/            # Suricata, Zeek, Wazuh and Shuffle content
├── deception/           # Decoy factory, honeytokens, /engage controller
├── crypto/              # Rosenpass benchmarks, CBOM radar
└── tests/               # Integration, end-to-end and isolation tests
```

## 15. Team

| | Role | Focus |
|---|---|---|
| **Partner 1** — *Name* · [GitHub](#) · [LinkedIn](#) | Network, routing & cloud lead | NetBox-driven sites, FRR (OSPF, BGP, FlowSpec, RPKI), FlowSpec controller and `/engage` API, OpenTofu cloud hub, post-quantum tunnels, decoy factory |
| **Partner 2** — *Name* · [GitHub](#) · [LinkedIn](#) | Detection, deception & crypto lead | Repository and CI, Suricata/Zeek/Wazuh detections, Shuffle block-or-engage workflow, honeytokens and decoy recording, learning loop, PQ benchmarks |

Each partner reviews all of the other's work, so both can explain and operate the entire system.

## 16. Legal and ethical notice

MIRAGE is an **educational and research lab**. All attack simulations are run **exclusively against infrastructure owned and controlled by the authors**. Do not use any part of this project against systems you are not explicitly authorised to test. All honeytokens in this repository are fake and grant access to nothing.

## 17. References

- MITRE Engage — <https://engage.mitre.org/>
- MITRE ATT&CK — <https://attack.mitre.org/>
- RFC 8955 — Dissemination of Flow Specification Rules — <https://www.rfc-editor.org/rfc/rfc8955>
- RFC 8210 — The RPKI to Router Protocol, Version 1 — <https://www.rfc-editor.org/rfc/rfc8210>
- RFC 6811 — BGP Prefix Origin Validation — <https://www.rfc-editor.org/rfc/rfc6811>
- NIST SP 1800-14 — Protecting the Integrity of Internet Routing — <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-14.pdf>
- Rosenpass — <https://rosenpass.eu/>
- CycloneDX (including CBOM) — <https://cyclonedx.org/>
- FRRouting documentation — <https://docs.frrouting.org/>
- GoBGP FlowSpec — <https://github.com/osrg/gobgp/blob/master/docs/sources/flowspec.md>
- Cyber deception: TCP stealth redirection to on-demand honeypots — <https://arxiv.org/abs/2402.09191>
