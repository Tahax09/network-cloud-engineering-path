# Network & Cloud Engineering Path

An Obsidian knowledge base for self-study in **networking, cloud, and infrastructure engineering**, maintained with an LLM study coach. Course transcripts are turned into consistent lesson pages, each tied back to a hands-on k3s lab, AWS VPC, and enterprise practice.

![Lessons](https://img.shields.io/badge/lessons-87-blue) ![Network+](https://img.shields.io/badge/Network%2B%20N10--009-course%20complete-success) ![GCP](https://img.shields.io/badge/GCP%20Networking-course%204%20of%206-yellow) ![Quizzes](https://img.shields.io/badge/quizzes-12-informational) ![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)

---

## Contents

- [Repository Layout](#repository-layout)
- [How a Lesson Page Works](#how-a-lesson-page-works)
- [CompTIA Network+ N10-009](#comptia-network-n10-009)
- [Google Cloud Networking](#google-cloud-networking)
- [Wireshark 101](#wireshark-101-packet-analysis-essentials)
- [KCNA](#kubernetes-and-cloud-native-associate-kcna)
- [Scenario Walkthroughs & Practice Labs](#scenario-walkthroughs--practice-labs)
- [Quizzes & Practice Exams](#quizzes--practice-exams)
- [Concept Reference](#concept-reference)
- [Labs](#labs)
- [Certification Roadmap](#certification-roadmap)
- [Using the Vault](#using-the-vault)
- [License](#license)

---

## Repository Layout

```
.
├── CLAUDE.md                     # Wiki schema, page formats, ingest workflow
├── raw/                          # Source material, never edited
│   ├── course_tracker.md         # Lesson tracking table
│   ├── assets/wireshark-101/     # Course PCAPs + Wireshark profiles
│   └── transcripts/
│       ├── network-plus/         # Lxx_Topic.txt
│       ├── gcp/                  # GCPxx_Topic.txt
│       ├── wireshark/            # WSxx_Topic.txt
│       └── kcna/                 # KCNAxx_Topic.txt
└── wiki/
    ├── index.md                  # Full catalog of every page
    ├── overview.md               # Goals, roadmap, current status
    ├── log.md                    # Append-only activity log
    ├── lessons/
    │   ├── network-plus/         # "Lxx - Title.md"
    │   ├── gcp/                  # "GCPxx - Title.md"
    │   ├── wireshark/            # "WSxx - Title.md"
    │   └── kcna/                 # "KCNAxx - Title.md"
    ├── concepts/                 # Cross-lesson reference pages
    ├── certs/                    # Per-certification progress, exam traps, weak areas
    ├── quizzes/                  # One folder per course
    │   ├── network-plus/         # NQ graded · PE practice exams · WD drills
    │   ├── gcp/                  # GQ graded
    │   ├── wireshark/            # WQ quizzes
    │   └── interview/            # IQ interview prep
    ├── scenarios/gcp/            # GSxx scenario walkthroughs + topology guide
    ├── scenarios/azure/          # AZSxx Azure scenario walkthroughs
    └── labs/                     # Hands-on lab notes; labs/practice/ = GPLxx practice labs
```

## How a Lesson Page Works

Every lesson follows the same structure, defined in [CLAUDE.md](CLAUDE.md):

| Section | Purpose |
|---------|---------|
| Summary | What the objective covers and what the exam tests |
| Core Concepts | Mechanisms, tables, diagrams, transcript corrections |
| Key Terms | Glossary for quick review |
| Real-World Connections | k3s lab, AWS/GCP equivalents, enterprise and telecom practice |
| Troubleshooting Scenario | Worked incident using the 7-step methodology |
| Hands-On Ideas | Commands and lab exercises |
| Quiz | Scenario questions with answer key |
| Weak Areas to Revisit | Filled in from graded quiz results |

When a lecture states something inaccurate (or the auto-captions garble a term), the page flags it inline as a **Transcript correction** or **Caption note**.

---

## CompTIA Network+ N10-009

All 25 lessons across the five exam domains are complete. Domain weights: 1.0 Concepts 23% · 2.0 Implementation 20% · 3.0 Operations 19% · 4.0 Security 14% · 5.0 Troubleshooting 24%.

| ID | Lesson | Obj | Key topics |
|----|--------|-----|-----------|
| [L01](wiki/lessons/network-plus/L01%20-%20The%20OSI%20Model.md) | The OSI Model | 1.1 | Layers, encapsulation, PDUs |
| [L02](wiki/lessons/network-plus/L02%20-%20Networking%20Appliances%20%26%20Applications.md) | Networking Appliances & Applications | 1.2 | Routers, switches, firewalls, IDS/IPS, LB, proxy, CDN |
| [L03](wiki/lessons/network-plus/L03%20-%20Network%20Virtualization%20%26%20Cloud%20Technologies.md) | Network Virtualization & Cloud Technologies | 1.3 | NFV, VPC, cloud service & deployment models |
| [L04](wiki/lessons/network-plus/L04%20-%20Ports%2C%20Protocols%20%26%20Services.md) | Ports, Protocols & Services | 1.4 | Port table, TCP/UDP, IP protocol types |
| [L05](wiki/lessons/network-plus/L05%20-%20Network%20Transmission%20-%20Media%2C%20Standards%20%26%20Connectors.md) | Network Transmission - Media, Standards & Connectors | 1.5 | Copper/fiber, 802.11, connectors, transceivers |
| [L06](wiki/lessons/network-plus/L06%20-%20Network%20Topologies%2C%20Architectures%20%26%20Traffic%20Flows.md) | Network Topologies, Architectures & Traffic Flows | 1.6 | Three-tier, spine-leaf, N-S / E-W traffic |
| [L07](wiki/lessons/network-plus/L07%20-%20IP%20Addressing.md) | IP Addressing | 1.7 | IPv4/IPv6, RFC 1918, CIDR, VLSM, subnetting |
| [L08](wiki/lessons/network-plus/L08%20-%20Modern%20Networks.md) | Modern Networks | 1.8 | SDN, SD-WAN, VXLAN, Zero Trust, SASE, IaC |
| [L09](wiki/lessons/network-plus/L09%20-%20Routing%20Technologies.md) | Routing Technologies | 2.1 | Static, OSPF, EIGRP, BGP, NAT/PAT, FHRP |
| [L10](wiki/lessons/network-plus/L10%20-%20Switching%20Technologies.md) | Switching Technologies | 2.2 | VLANs, 802.1Q, STP/RSTP, EtherChannel, LACP |
| [L11](wiki/lessons/network-plus/L11%20-%20Wireless%20Devices%20and%20Technologies.md) | Wireless Devices and Technologies | 2.3 | 802.11 standards, WPA2/3, channels, MIMO |
| [L12](wiki/lessons/network-plus/L12%20-%20Physical%20Installations.md) | Physical Installations | 2.4 | MDF/IDF, racks, UPS/PDU, environmental |
| [L13](wiki/lessons/network-plus/L13%20-%20Organizational%20Processes%20and%20Procedures.md) | Organizational Processes and Procedures | 3.1 | Documentation, lifecycle, change & config mgmt |
| [L14](wiki/lessons/network-plus/L14%20-%20Network%20Monitoring.md) | Network Monitoring | 3.2 | SNMP, syslog, NetFlow, packet capture, SIEM |
| [L15](wiki/lessons/network-plus/L15%20-%20Disaster%20Recovery.md) | Disaster Recovery | 3.3 | RPO/RTO, MTBF/MTTR, hot/warm/cold sites |
| [L16](wiki/lessons/network-plus/L16%20-%20IP%20Services.md) | IP Services | 3.4 | DHCP/DORA, SLAAC, DNS records, DNSSEC, NTP/PTP |
| [L17](wiki/lessons/network-plus/L17%20-%20Network%20Access%20and%20Management.md) | Network Access and Management | 3.5 | IPsec, TLS VPN, split/full tunnel, jump box, OOB |
| [L18](wiki/lessons/network-plus/L18%20-%20Basic%20Network%20Security.md) | Basic Network Security | 4.1 | Crypto, PKI, MFA, LDAP/SAML/RADIUS/TACACS+, compliance |
| [L19](wiki/lessons/network-plus/L19%20-%20Network%20Attacks.md) | Network Attacks | 4.2 | DDoS, VLAN hopping, MAC flooding, ARP/DNS poisoning, malware |
| [L20](wiki/lessons/network-plus/L20%20-%20Network%20Defense%20Techniques.md) | Network Defense Techniques | 4.3 | Hardening, 802.1X, port security, ACLs, filtering, zones |
| [L21](wiki/lessons/network-plus/L21%20-%20Network%20Troubleshooting%20Methodology.md) | Network Troubleshooting Methodology | 5.1 | 7-step methodology, OSI approaches, escalation |
| [L22](wiki/lessons/network-plus/L22%20-%20Troubleshooting%20Cabling%20and%20Physical%20Issues.md) | Troubleshooting Cabling and Physical Issues | 5.2 | Fiber/copper faults, duplex mismatch, CRC/runts/giants, PoE |
| [L23](wiki/lessons/network-plus/L23%20-%20Network%20Service%20Troubleshooting.md) | Network Service Troubleshooting | 5.3 | STP, VLAN/trunk, default route, DHCP exhaustion, subnet mask |
| [L24](wiki/lessons/network-plus/L24%20-%20Troubleshooting%20Network%20Performance%20Issues.md) | Troubleshooting Network Performance Issues | 5.4 | Bandwidth vs throughput, latency/jitter/loss, Wi-Fi issues |
| [L25](wiki/lessons/network-plus/L25%20-%20Troubleshooting%20Tools.md) | Troubleshooting Tools | 5.5 | Wireshark, ping/traceroute, dig, tcpdump, Nmap, show commands |

Progress, exam traps, and weak areas: [wiki/certs/network-plus.md](wiki/certs/network-plus.md)

---

## Google Cloud Networking

*Networking in Google Cloud* is a six-course program: Fundamentals ✅ · Routing and Addressing ✅ · Network Architecture ✅ · **Network Security** (in progress) · Load Balancing · Hybrid and Multicloud.

### Course 2: Routing and Addressing

| ID | Lesson | Key topics |
|----|--------|-----------|
| [GCP01](wiki/lessons/gcp/GCP01%20-%20Routes%20and%20Route%20Preferences.md) | Routes and Route Preferences | System/custom/dynamic routes, priority, Cloud Router |
| [GCP02](wiki/lessons/gcp/GCP02%20-%20IPv6%20in%20Google%20Cloud.md) | IPv6 in Google Cloud | Dual-stack subnets, /96 per VM, IPv6 routing |
| [GCP03](wiki/lessons/gcp/GCP03%20-%20BYOIP%20-%20Bring%20Your%20Own%20IP.md) | BYOIP - Bring Your Own IP | Bring your own public IP ranges into Google Cloud |
| [GCP04](wiki/lessons/gcp/GCP04%20-%20Cloud%20DNS.md) | Cloud DNS | Public/private zones, server & routing policies |
| [GCP06](wiki/lessons/gcp/GCP06%20-%20Module%20Debrief%20-%20Routing%20%26%20Addressing.md) | Module Debrief - Routing & Addressing | Module quick reference |
| [GCP07](wiki/lessons/gcp/GCP07%20-%20Private%20Connection%20Options%20-%20Overview.md) | Private Connection Options - Overview | Option map: PGA, PSC, PSA, Serverless VPC Access, Cloud NAT |
| [GCP08](wiki/lessons/gcp/GCP08%20-%20Private%20Google%20Access.md) | Private Google Access | Per-subnet access to Google APIs, on-prem via VPN + DNS |
| [GCP09](wiki/lessons/gcp/GCP09%20-%20Private%20Service%20Connect.md) | Private Service Connect | Endpoints, service attachments, PSC interface |
| [GCP10](wiki/lessons/gcp/GCP10%20-%20Private%20Services%20Access.md) | Private Services Access | Peering-based access to managed services (Cloud SQL) |
| [GCP11](wiki/lessons/gcp/GCP11%20-%20Cloud%20NAT.md) | Cloud NAT | Distributed outbound NAT, manual/auto IPs, private NAT |
| [GCP12](wiki/labs/GCP12%20-%20Lab%20-%20Implement%20Private%20Google%20Access%20and%20Cloud%20NAT.md) | Lab: Implement Private Google Access and Cloud NAT | Hands-on: no-external-IP VM, IAP SSH, PGA, Cloud NAT, NAT logging |
| [GCP13](wiki/lessons/gcp/GCP13%20-%20Module%20Debrief%20-%20Private%20Connection%20Options.md) | Module Debrief - Private Connection Options | Module quick reference + decision table |

### Course 3: Network Architecture

| ID | Lesson | Key topics |
|----|--------|-----------|
| [GCP14](wiki/lessons/gcp/GCP14%20-%20Network%20Architecture%20-%20Course%20Introduction.md) | Network Architecture - Course Introduction | Modules: Intro to Network Architecture (subnets, routes, firewalls, LB) · Network Topologies |
| [GCP15](wiki/lessons/gcp/GCP15%20-%20Cloud%20Network%20Architecture%20Overview.md) | Cloud Network Architecture Overview | Design process & metrics, GCP networking toolkit, Premium vs Standard tier, multi-region 3-tier redesign |
| [GCP16](wiki/lessons/gcp/GCP16%20-%20Getting%20Started%20with%20Network%20Architecture.md) | Getting Started with Network Architecture | Considerations, stakeholders → requirements → HLD → LLD → BoM, CapEx/OpEx |
| [GCP17](wiki/lessons/gcp/GCP17%20-%20Module%20Introduction%20-%20Network%20Topologies.md) | Module Introduction - Network Topologies | Hub-and-spoke, mesh, mirrored, gated; NCC lab |
| [GCP18](wiki/lessons/gcp/GCP18%20-%20Hub-and-Spoke%20Topology.md) | Hub-and-Spoke Topology | Peering vs VPN vs NCC, transitivity, VPC/hybrid spokes, router appliance |
| [GCP19](wiki/labs/GCP19%20-%20Lab%20-%20Implement%20a%20Hub-and-Spoke%20Network%20Using%20Network%20Connectivity%20Center.md) | Lab: Implement a Hub-and-Spoke Network Using NCC | Two isolated VPCs → NCC mesh hub → ping works; Network Topology |
| [GCP20](wiki/lessons/gcp/GCP20%20-%20Other%20Topologies%20-%20Mesh%2C%20Mirrored%2C%20Gated.md) | Other Topologies - Mesh, Mirrored, Gated | Full vs partial mesh, mirrored DR/dev-test, gated egress/ingress |
| [GCP21](wiki/lessons/gcp/GCP21%20-%20Getting%20Topology%20Data.md) | Getting Topology Data | Network Topology: entities/hierarchies, 6-week hourly snapshots, metrics, Charlie LB latency case |
| [GCP22](wiki/lessons/gcp/GCP22%20-%20Best%20Practices%20for%20Connectivity%20and%20Topologies.md) | Best Practices for Connectivity and Topologies | SLAs, centralized hybrid hub VPC + custom routes, APIs via Apigee/LB, capacity optimization, two authoritative DNS |

### Course 4: Network Security

| ID | Lesson | Key topics |
|----|--------|-----------|
| [GCP23](wiki/lessons/gcp/GCP23%20-%20Network%20Security%20-%20Course%20Introduction.md) | Network Security - Course Introduction | Modules: DDoS protection · Controlling access to VPC networks · Advanced security monitoring and analysis |
| [GCP24](wiki/lessons/gcp/GCP24%20-%20Module%20Introduction%20-%20DDoS%20Protection.md) | Module Introduction - DDoS Protection | Module map: attacks → Google mitigation → partner products → lab |
| [GCP25](wiki/lessons/gcp/GCP25%20-%20How%20DDoS%20Attacks%20Work.md) | How DDoS Attacks Work | Botnets, volumetric vs protocol vs L7, bisection bandwidth, 46M/398M rps records |
| [GCP26](wiki/lessons/gcp/GCP26%20-%20Google%20Cloud%20DDoS%20Mitigations.md) | Google Cloud DDoS Mitigations | LB built-in defense, attack surface, CDN, Apigee, Cloud Armor (WAF, rate limits, Adaptive Protection), Standard vs Enterprise |
| [GCP27](wiki/lessons/gcp/GCP27%20-%20Types%20of%20Complementary%20Partner%20Products.md) | Types of Complementary Partner Products | 5 partner categories (data, infrastructure, logging/monitoring, identity, compliance), NVA insertion pattern |
| [GCP28](wiki/labs/GCP28%20-%20Lab%20-%20Configuring%20Traffic%20Blocklisting%20with%20Google%20Cloud%20Armor.md) | Lab: Configuring Traffic Blocklisting with Google Cloud Armor | Hands-on: verify global App LB, access-test VM, deny-404 blocklist rule, Cloud Armor logs |
| [GCP29](wiki/lessons/gcp/GCP29%20-%20Module%20Introduction%20-%20Controlling%20Access%20to%20VPC%20Networks.md) | Module Introduction - Controlling Access to VPC Networks | Control plane (IAM, hierarchy, Org Policy) vs data plane (firewall rules) |
| [GCP30](wiki/lessons/gcp/GCP30%20-%20IAM%20Roles.md) | IAM Roles | Hierarchy inheritance, deny policies first, permission anatomy, Network Viewer/Admin vs Security Admin, custom roles |
| [GCP31](wiki/lessons/gcp/GCP31%20-%20Firewall%20Rules.md) | Firewall Rules | Stateful distributed rules, 5 parameters, priority/deny-wins-tie, implied + default rules, SA vs tag targets, Cloud NGFW hierarchical/network policies, Firewall Insights |
| [GCP32](wiki/labs/GCP32%20-%20Lab%20-%20Configuring%20VPC%20Firewalls.md) | Lab: Configuring VPC Firewalls | Hands-on: auto-mode VPC, delete default network, tag-based SSH rule, internal ICMP, priority 500 vs 2000, egress deny |
| [GCP33](wiki/lessons/gcp/GCP33%20-%20Cloud%20IDS.md) | Cloud IDS | Managed IDS (detect only): IDS endpoints + Packet Mirroring, Palo Alto engine, north-south + east-west, PSA prerequisite, 5 Gbps/endpoint |
| [GCP34](wiki/labs/GCP34%20-%20Lab%20-%20Getting%20Started%20with%20Cloud%20IDS.md) | Lab: Getting Started with Cloud IDS | Hands-on: PSA + IDS endpoint + mirroring, low→critical test signatures, duplicate detections, emergency firewall block |
| [GCP35](wiki/lessons/gcp/GCP35%20-%20Secure%20Web%20Proxy.md) | Secure Web Proxy | Managed egress forward proxy: identity (SA/secure tag/mTLS) + host/URL rules, default deny, URL lists, TLS inspection for paths |
| [GCP36](wiki/lessons/gcp/GCP36%20-%20Module%20Introduction%20-%20Advanced%20Security%20Monitoring%20and%20Analysis.md) | Module Introduction - Advanced Security Monitoring and Analysis | Module map: Packet Mirroring → best practices → quiz |
| [GCP37](wiki/lessons/gcp/GCP37%20-%20Packet%20Mirroring%20for%20Network%20Traffic%20Inspection.md) | Packet Mirroring for Network Traffic Inspection | Full-packet clones to an ILB collector, host egress cost, filters (ranges × protocols ≤ 30), region/NIC rules, PCI forensics |
| [GCP38](wiki/lessons/gcp/GCP38%20-%20Network%20Security%20Best%20Practices.md) | Network Security Best Practices | Eight practices (zero trust, secure hybrid, no default network, perimeter, IDS+mirroring, WAF, IaC, monitoring) mapped to tools |

### Course 5: Load Balancing

| ID | Lesson | Key topics |
|----|--------|------------|
| [GCP39](wiki/lessons/gcp/GCP39%20-%20Load%20Balancing%20-%20Course%20Introduction.md) | Load Balancing - Course Introduction | Course 5 map: LB overview, hybrid LB, traffic management, ILB next hops, Cloud CDN + Armor, caching |
| [GCP40](wiki/lessons/gcp/GCP40%20-%20Module%20Introduction%20-%20Hybrid%20Load%20Balancing%20and%20Traffic%20Management.md) | Module Introduction - Hybrid Load Balancing and Traffic Management | Backend service vs bucket, Application / proxy / passthrough LBs, five NEG types (zonal, internet, serverless, PSC, hybrid) |
| [GCP41](wiki/lessons/gcp/GCP41%20-%20Hybrid%20Load%20Balancing.md) | Hybrid Load Balancing | Hybrid NEG (NON_GCP_PRIVATE_IP_PORT), closest zone, global dynamic routing, health-check range advertisement, same-region internal ALB, encryption, bursting |
| [GCP42](wiki/lessons/gcp/GCP42%20-%20Traffic%20Management.md) | Traffic Management | URL map: host rules, path matchers (longest match), route rules (priority), weighted splits, retries/mirroring/CORS; /video/* rules |
| [GCP43](wiki/labs/GCP43%20-%20Lab%20-%20Configuring%20Traffic%20Management%20with%20a%20Load%20Balancer.md) | Lab: Configuring Traffic Management with a Load Balancer | Hands-on: regional internal ALB, proxy-only subnet, blue/green backend services, 70/30 weighted route rule |
| [GCP44](wiki/lessons/gcp/GCP44%20-%20Internal%20Network%20Load%20Balancers%20as%20Next%20Hops.md) | Internal Network Load Balancers as Next Hops | Next-hop ILB by name/IP/URL (IP allows peered VPC), NAT/firewall NVAs, peering export, global access, no ECMP across ILBs |
| [GCP45](wiki/lessons/gcp/GCP45%20-%20Cloud%20CDN.md) | Cloud CDN | Cache modes (USE_ORIGIN_HEADERS / CACHE_ALL_STATIC default / FORCE_CACHE_ALL), hit/miss flow, Age header, CDN Interconnect |
| [GCP46](wiki/lessons/gcp/GCP46%20-%20Google%20Cloud%20Armor%20with%20Cloud%20CDN.md) | Google Cloud Armor with Cloud CDN | Edge security policies (before cache, IP/geo) vs backend policies (WAF, rate limits) |
| [GCP47](wiki/labs/GCP47%20-%20Lab%20-%20Cloud%20Armor%20Edge%20Security%20Policies%20for%20Cloud%20CDN.md) | Lab: Cloud Armor Edge Security Policies for Cloud CDN | Hands-on GSP878: cache populated, origin deleted, deny-all edge policy 403, removed → 200 from cache (Age) |
| [GCP48](wiki/lessons/gcp/GCP48%20-%20Load%20Balancer%20Optimization%20Strategies.md) | Load Balancer Optimization Strategies | Autoscaling on LB utilization, right-sizing, monitoring/billing/labels, CUDs, Spot VMs, CDN offload |

### Course 6: Hybrid and Multicloud

| ID | Lesson | Key topics |
|----|--------|------------|
| [GCP49](wiki/lessons/gcp/GCP49%20-%20Hybrid%20and%20Multicloud%20-%20Course%20Introduction.md) | Hybrid and Multicloud - Course Introduction | Course 6 map: connectivity options (Interconnect) and Cloud VPN (HA VPN, NCC) |
| [GCP50](wiki/lessons/gcp/GCP50%20-%20Module%20Introduction%20-%20Connectivity%20Options.md) | Module Introduction - Connectivity Options | Module map: VPN/Interconnect overview → Dedicated → Partner → Cross-Cloud |
| [GCP51](wiki/lessons/gcp/GCP51%20-%20Connectivity%20Options.md) | Connectivity Options | VPN vs Dedicated vs Partner vs Cross-Cloud: capacity, encryption, lead time, decision flow |
| [GCP52](wiki/lessons/gcp/GCP52%20-%20Dedicated%20Interconnect.md) | Dedicated Interconnect | Own router in Google colo, LOA-CFA, BGP over VLAN attachments, 10/100/400G circuits, 99.9 vs 99.99 topologies |
| [GCP53](wiki/lessons/gcp/GCP53%20-%20Partner%20Interconnect.md) | Partner Interconnect | Service provider, pairing key, 50 Mbps–50 Gbps, Layer 2 (you run BGP) vs Layer 3 (provider runs BGP) |
| [GCP54](wiki/lessons/gcp/GCP54%20-%20Cross-Cloud%20Interconnect.md) | Cross-Cloud Interconnect | Google-provisioned links to AWS/Azure/OCI/Alibaba, primary + redundant ports, SLA, MACsec scope, NCC site-to-site |
| [GCP55](wiki/lessons/gcp/GCP55%20-%20Module%20Introduction%20-%20Cloud%20VPN.md) | Module Introduction - Cloud VPN | Module map: overview, HA VPN topologies, lab, path selection, NCC |
| [GCP56](wiki/lessons/gcp/GCP56%20-%20Cloud%20VPN%20Overview.md) | Cloud VPN Overview | When to use VPN, HA VPN (2 interfaces, BGP, 99.99%) vs Classic VPN, selective advertisement |
| [GCP57](wiki/lessons/gcp/GCP57%20-%20HA%20VPN%20Topologies.md) | HA VPN Topologies | Peer redundancy types, AWS (4 tunnels, TGW ECMP), HA-to-HA, HA VPN over Interconnect (2 routers), active/passive |
| [GCP58](wiki/labs/GCP58%20-%20Lab%20-%20Configuring%20Google%20Cloud%20HA%20VPN.md) | Lab: Configuring Google Cloud HA VPN | Hands-on: two VPCs, HA VPN gateways, 4 tunnels, BGP on 169.254/30s, global routing for region 2, tunnel failover |
| [GCP59](wiki/lessons/gcp/GCP59%20-%20Influence%20Best%20Path%20Selection.md) | Influence Best Path Selection | Advertised route priority → BGP MED (0–65535, default 100, lower wins) + region-to-region cost 201–9999 in global mode |
| [GCP60](wiki/lessons/gcp/GCP60%20-%20Network%20Connectivity%20Center.md) | Network Connectivity Center | Hub with VPC spokes and hybrid spokes (VPN, VLAN, router appliance), site-to-site data transfer |

The geolocation traffic-steering lab lives in [wiki/labs/gcp-geolocation-lab.md](wiki/labs/gcp-geolocation-lab.md). Progress: [wiki/certs/gcp-networking.md](wiki/certs/gcp-networking.md)

---

## Wireshark 101: Packet Analysis Essentials

Lab-heavy protocol analysis course, running in parallel with Google Cloud. Course PCAPs and instructor profiles live in `raw/assets/wireshark-101/`.

| ID | Lesson | Lab file | Key topics |
|----|--------|----------|-----------|
| [WS00](wiki/lessons/wireshark/WS00%20-%20Introduction.md) | Introduction | — | Why packet analysis, course files, instructor profiles |
| [WS01](wiki/lessons/wireshark/WS01%20-%20Pre-Lesson%20-%20Your%20First%20Lab.md) | Pre-Lesson - Your First Lab | Pre-Lab-SlowNetwork.pcapng | Client vs network vs server: 105 ms RTT, 20.6 s server think time |
| [WS02](wiki/lessons/wireshark/WS02%20-%20Your%20First%20Packet%20Capture.md) | Your First Packet Capture | — (live capture) | Interfaces, save as pcapng, Capture Options, ring buffers |
| [WS03](wiki/lessons/wireshark/WS03%20-%20Where%20to%20Capture%20on%20the%20Network.md) | Where to Capture on the Network | — (concepts) | Endpoint vs SPAN vs TAP vs cloud mirroring, SPAN oversubscription |
| [WS04](wiki/lessons/wireshark/WS04%20-%20Packet%20Capture%20-%20Best%20Practices.md) | Packet Capture - Best Practices | — (concepts) | No capture filter first, client first, ring buffer, capture the problem, TAP, multi-point |
| [WS05](wiki/lessons/wireshark/WS05%20-%20The%20Default%20Interface.md) | The Default Interface | Pre-Lab-SlowNetwork.pcapng | Packet List / Details / Bytes panes, profile in status bar, coloring rules |
| [WS06](wiki/lessons/wireshark/WS06%20-%20Configuring%20Columns.md) | Configuring Columns | Pre-Lab-SlowNetwork.pcapng | Delta time column, UTC vs local time, TTL column, 3 ways to add columns |
| [WS07](wiki/lessons/wireshark/WS07%20-%20Coloring%20Traffic.md) | Coloring Traffic | Pre-Lab-SlowNetwork.pcapng | TCP SYN coloring rule, drag-to-filter, rule priority, instructor's Cybersec rules |
| [WS08](wiki/lessons/wireshark/WS08%20-%20Creating%20Profiles.md) | Creating Profiles | Pre-Lab-SlowNetwork.pcapng | Profile = settings bundle; Copy-from coloring rules; Frame metadata fields |
| [WS09](wiki/lessons/wireshark/WS09%20-%20Saving%20Filter%20Buttons.md) | Saving Filter Buttons | Pre-Lab-SlowNetwork.pcapng | Bad TCP button, grouped buttons, field references, signature buttons, 4.x syntax fixes |
| [WS10](wiki/lessons/wireshark/WS10%20-%20The%20Statistics%20View.md) | The Statistics View | Pre-Lab-SlowNetwork.pcapng | Conversations & Endpoints per layer, asymmetric next-hop MACs, tshark -z |
| [WS11](wiki/lessons/wireshark/WS11%20-%20The%20Anatomy%20of%20a%20Packet.md) | The Anatomy of a Packet | Lab 1-IntrotoWireshark.pcapng | Encapsulation, dissector chain, encrypted payload vs readable headers |
| [WS12](wiki/lessons/wireshark/WS12%20-%20The%20Ethernet%20Frame.md) | The Ethernet Frame | Lab 1-IntrotoWireshark.pcapng | DMAC/SMAC/EtherType (0x0800, 0x0806, 0x86DD), FCS not captured, MTU 1500 |
| [WS13](wiki/lessons/wireshark/WS13%20-%20The%20IP%20Header.md) | The IP Header | Lab 1-IntrotoWireshark.pcapng | IPv4 fields, TTL 255/128/64 hop estimate, IP ID, DF/MF, protocol 6/17, checksum validation off |
| [WS14](wiki/lessons/wireshark/WS14%20-%20The%20TCP%20Header.md) | - The TCP Header | Lab 1-IntrotoWireshark.pcapng | Ports, seq/ack, header length 20–60, flags, window, SYN options, bracketed Wireshark fields |
| [WS15](wiki/lessons/wireshark/WS15%20-%20UDP-based%20Applications.md) | - UDP-based Applications | Lab 1-IntrotoWireshark.pcapng | 8-byte header, connectionless, DNS retries, QUIC |
| [WS16](wiki/lessons/wireshark/WS16%20-%20Lab%201%20-%20Intro%20to%20Wireshark.md) | - Lab 1: Intro to Wireshark | Lab 1-IntrotoWireshark.pcapng | Capture file comments, 7 IP vs 9 TCP conversations, frame.comment, tcp.analysis.flags |

Progress: [wiki/certs/wireshark-101.md](wiki/certs/wireshark-101.md)

---

## Kubernetes and Cloud Native Associate (KCNA)

Entry-level Kubernetes course (Pearson, Sander van Vugt), tied to the k3s lab.

| ID | Lesson | Key topics |
|----|--------|-----------|
| [KCNA01](wiki/lessons/kcna/KCNA01%20-%20Cloud%20Native%20Architecture.md) | Cloud Native Architecture | Containers, declarative API, microservices, service mesh, serverless, reconciliation |
| [KCNA02](wiki/lessons/kcna/KCNA02%20-%20Cloud%20Native%20Components.md) | Cloud Native Components | Decoupling, ConfigMaps and Secrets, immutable infrastructure, DevOps vs GitOps, ARM64 vs amd64 images |
| [KCNA03](wiki/lessons/kcna/KCNA03%20-%20Serverless%20Computing.md) | Serverless Computing | FaaS, cold starts, Knative, CloudEvents, when serverless fits, private network access |
| [KCNA04](wiki/lessons/kcna/KCNA04%20-%20Scalability.md) | Scalability | Horizontal vs vertical, HPA formula, pods vs nodes, choosing an autoscaler |
| [KCNA05](wiki/lessons/kcna/KCNA05%20-%20Microservices.md) | Microservices | Monolith vs microservices, service discovery, rolling updates, zero downtime, CI/CD per service |
| [KCNA06](wiki/lessons/kcna/KCNA06%20-%20The%2012-Factor%20App.md) | The 12-Factor App | All 12 factors mapped to Kubernetes, config, stateless apps, build/release/run, logs |
| [KCNA07](wiki/lessons/kcna/KCNA07%20-%20Standards%20in%20Cloud%20Native%20Computing.md) | Standards in Cloud Native Computing | OCI, CRI, CNI, CSI, how a pod starts, SMI replaced by Gateway API |
| [KCNA08](wiki/lessons/kcna/KCNA08%20-%20The%20Role%20of%20the%20CNCF.md) | The Role of the CNCF | Sandbox, incubating, graduated, TOC, minimal viable governance, choosing a project |
| [KCNA09](wiki/lessons/kcna/KCNA09%20-%20Job%20Roles%20in%20a%20Cloud%20Native%20Environment.md) | Job Roles in a Cloud Native Environment | Cloud native roles, DevOps vs SRE, SLI, SLO, SLA, error budgets |
| [KCNA10](wiki/lessons/kcna/KCNA10%20-%20Exploring%20Containers.md) | Exploring Containers | Images, registries, runtimes, containers vs VMs, namespaces and cgroups, exit codes |
| [KCNA11](wiki/lessons/kcna/KCNA11%20-%20Understanding%20Namespaces%20and%20Cgroups.md) | Understanding Namespaces and Cgroups | The eight namespaces, pod networking, user namespaces, CPU throttling, OOMKilled |
| [KCNA12](wiki/lessons/kcna/KCNA12%20-%20Container%20Runtimes.md) | Container Runtimes | Docker, Podman, containerd, CRI-O, runc, how the layers connect, dockershim, crictl |

Progress: [wiki/certs/kcna.md](wiki/certs/kcna.md)

---

## Scenario Walkthroughs & Practice Labs

Step-by-step explanations of every course scenario (context → architecture diagram → diagnosis workflow → commands → why → verify), plus original practice labs with hidden solutions. Diagrams are Mermaid (render in Obsidian and GitHub).

| ID | Page | Covers |
|----|------|--------|
| [GS01](wiki/scenarios/gcp/GS01%20-%20Private%20Connectivity%20Scenarios.md) | Private connectivity scenarios — 8 walkthroughs with diagrams | GCP07–GCP13 |
| [GS02](wiki/scenarios/gcp/GS02%20-%20Network%20Topologies%20Explained.md) | Topologies explained — how, when, pros/cons, implementation | GCP17–GCP20 |
| [GS03](wiki/scenarios/gcp/GS03%20-%20Architecture%20and%20Topology%20Scenarios.md) | Architecture & topology scenarios — 8 walkthroughs with diagrams | GCP14–GCP20 |
| [GPL01](wiki/labs/practice/GPL01%20-%20Private%20Connectivity%20Practice%20Labs.md) | Practice labs: hardened VPC, PSC overlap, PSA hybrid, NAT load, PSC for APIs | GCP07–GCP13 |
| [GPL02](wiki/labs/practice/GPL02%20-%20Architecture%20and%20Topology%20Practice%20Labs.md) | Practice labs: 3-tier SA firewall, NCC star, VPN hub, failover, gated egress, mirrored IaC | GCP14–GCP20 |
| [GS04](wiki/scenarios/gcp/GS04%20-%20Network%20Security%20Scenarios.md) | Network security scenarios: L7 flood, least-privilege IAM, org firewall guardrail, lateral movement + IDS, SWP egress, VPC-SC exfiltration |
| [GS05](wiki/scenarios/gcp/GS05%20-%20Load%20Balancing%20Scenarios.md) | Load balancing scenarios: LB picker, canary + header routing, hybrid bursting, geo-licensed CDN, NVA next hop, cost cuts |
| [GS06](wiki/scenarios/gcp/GS06%20-%20Hybrid%20and%20Multicloud%20Scenarios.md) | Hybrid scenarios: connection picker, 99.99% Interconnect, active/passive HA VPN, Azure CCI + NCC, L3 partner, VPN break-fix |
| [GS07](wiki/scenarios/gcp/GS07%20-%20Capstone%20-%20Cymbal%20Global%20Landing%20Zone.md) | Capstone design brief + reference landing zone, decision log mapped to all six courses, IP plan, failure drills |
| [AZS01](wiki/scenarios/azure/AZS01%20-%20Contoso%20Clinic%20Highly%20Available%20Web%20App.md) | Azure scenario: Contoso Clinic highly available web app — requirements → services, architecture + decision-tree diagrams, portal and CLI steps | AZ-900 |
| [GPL03](wiki/labs/practice/GPL03%20-%20Network%20Security%20Practice%20Labs.md) | Practice labs: Armor throttle preview→enforce, IAM deny, secure-tag firewall policy, DIY mirroring + Wireshark, SWP bypass guard, VPC-SC dry run |
| [GPL04](wiki/labs/practice/GPL04%20-%20Load%20Balancing%20Practice%20Labs.md) | Practice labs: canary + header URL map, hybrid NEG over HA VPN, CDN cache-mode matrix, NAT gateways as next-hop ILB, LB-utilization autoscaling |
| [GPL05](wiki/labs/practice/GPL05%20-%20Hybrid%20and%20Multicloud%20Practice%20Labs.md) | Practice labs: MED active/passive, regional vs global advertisements, NCC hybrid spokes, k3s home lab over HA VPN (strongSwan + FRR), break-fix drill |
| [GPL06](wiki/labs/practice/GPL06%20-%20Capstone%20Practice%20Lab.md) | Capstone build in Terraform: 10 verifiable milestones from IP plan to rebuild |
| [Scenario Drill](wiki/visualizations/gcp/GS04-07%20-%20Scenario%20Drill.html) | Interactive: 22 decision cards across Courses 4–6 + capstone |

---

## Quizzes & Practice Exams

### CompTIA Network+

| ID | Quiz | Covers |
|----|------|--------|
| [NQ01](wiki/quizzes/network-plus/NQ01_Networking_Concepts.md) | Networking Concepts (Coursera graded) | L01–L08 |
| [NQ02](wiki/quizzes/network-plus/NQ02_Networking_Concepts_Practice.md) | Networking Concepts (Practice) | L01–L08 |
| [NQ03](wiki/quizzes/network-plus/NQ03_Network_Implementation.md) | Network Implementation (Coursera graded) | L09 + L10–L12 |
| [NQ04](wiki/quizzes/network-plus/NQ04_Network_Operations.md) | Network Operations (Coursera graded) | L13–L17 |
| [NQ05](wiki/quizzes/network-plus/NQ05_Network_Security.md) | Network Security (Coursera graded) | L18–L20 |
| [NQ06](wiki/quizzes/network-plus/NQ06_Network_Troubleshooting.md) | Network Troubleshooting (Coursera graded) | L21–L25 |
| [PE01](wiki/quizzes/network-plus/PE01_Practice_Exam_1.md) | Practice Exam 1 — 90 Q, domain-weighted, original | L01–L25 |
| [WD01](wiki/quizzes/network-plus/WD01_Methodology_Drill.md) | Weak-Area Drill — Troubleshooting Methodology | L21–L22 |

### Google Cloud Networking

| ID | Quiz | Covers |
|----|------|--------|
| [GQ01](wiki/quizzes/gcp/GQ01_Private_Connection_Options.md) | GCP Private Connection Options (Coursera graded) | GCP07–GCP13 |
| [GQ03](wiki/quizzes/gcp/GQ03_Network_Topologies.md) | Network Topologies Quiz (Coursera graded) | GCP17–GCP22 |
| [GQ04](wiki/quizzes/gcp/GQ04_DDoS_Protection.md) | DDoS Protection Module Quiz (Coursera graded) | GCP24–GCP28 |
| [GQ05](wiki/quizzes/gcp/GQ05_Controlling_Access_to_VPC_Networks.md) | Controlling Access to VPC Networks Module Quiz (Coursera graded) | GCP29–GCP35 |
| [GQ06](wiki/quizzes/gcp/GQ06_Advanced_Security_Monitoring.md) | Advanced Security Monitoring and Analysis Module Quiz (Coursera graded) | GCP36–GCP38 |
| [GQ07](wiki/quizzes/gcp/GQ07_Hybrid_Load_Balancing_and_Traffic_Management.md) | Hybrid Load Balancing and Traffic Management Quiz (Coursera graded) | GCP40–GCP44 |
| [GQ08](wiki/quizzes/gcp/GQ08_Caching_and_Optimizing_Load_Balancing.md) | Caching and Optimizing Load Balancing Quiz (Coursera graded) | GCP44–GCP48 |
| [GQ09](wiki/quizzes/gcp/GQ09_Connectivity_Options.md) | Connectivity Options Quiz (Coursera graded) | GCP50–GCP54 |
| [GQ10](wiki/quizzes/gcp/GQ10_Cloud_VPN.md) | Cloud VPN Quiz (pending submission) | GCP55–GCP60 |

### Wireshark 101

| ID | Quiz | Covers |
|----|------|--------|
| [WQ01](wiki/quizzes/wireshark/WQ01_Introduction_to_Wireshark.md) | Introduction to Wireshark Quiz (Coursera) | WS00–WS04 |

### Interview Prep

| ID | Quiz | Covers |
|----|------|--------|
| [IQ01](wiki/quizzes/interview/IQ01_CCNA_Interview_Questions.md) | CCNA-level interview questions — self-test (Q1–Q80) | L01–L25 |

Graded quizzes are saved with an answer key and reasoning. Missed questions are recorded as weak areas on the cert page and the related lesson.

---

## Concept Reference

| Page | Covers |
|------|--------|
| [osi-model](wiki/concepts/osi-model.md) | Layers, encapsulation, TCP vs UDP |
| [network-devices](wiki/concepts/network-devices.md) | Router, switch, firewall, IDS/IPS, LB, proxy, CDN |
| [cloud-fundamentals](wiki/concepts/cloud-fundamentals.md) | IaaS/PaaS/SaaS, deployment models, SDN/NFV |
| [vpc-and-subnets](wiki/concepts/vpc-and-subnets.md) | VPC design, security groups, NAT, connectivity |
| [ports-and-protocols](wiki/concepts/ports-and-protocols.md) | Port table, IPsec, ICMP, RADIUS/TACACS+ |
| [network-media](wiki/concepts/network-media.md) | Wi-Fi standards, Ethernet, fiber, connectors |
| [network-topologies](wiki/concepts/network-topologies.md) | Three-tier, spine-leaf, N-S / E-W |
| [ip-addressing](wiki/concepts/ip-addressing.md) | Classes, RFC 1918, CIDR, VLSM, NAT |
| [modern-networks](wiki/concepts/modern-networks.md) | SDN, VXLAN, Zero Trust, SASE, IaC, IPv6 |
| [gcp-routing](wiki/concepts/gcp-routing.md) | Route types, Cloud Router, BGP, multi-NIC, BYOIP |
| [gcp-dns](wiki/concepts/gcp-dns.md) | Cloud DNS zones and policies |
| [gcp-network-architecture](wiki/concepts/gcp-network-architecture.md) | Design process, service tiers, topologies, Network Connectivity Center |
| [gcp-private-access](wiki/concepts/gcp-private-access.md) | PGA, PSC, PSA, Cloud NAT + AWS mapping |
| [gcp-product-map](wiki/concepts/gcp-product-map.md) | Google Cloud products, their use, and AWS/Azure equivalents |
| [gcp-command-anatomy](wiki/concepts/gcp-command-anatomy.md) | gcloud command anatomy: each part and flag explained, what it does and when to use it |
| [azure-cloud-concepts](wiki/concepts/azure-cloud-concepts.md) | AZ-900 Domain 1: cloud benefits, CapEx/OpEx, deployment models, shared responsibility |
| [azure-product-map](wiki/concepts/azure-product-map.md) | 12 Azure service categories with AWS/GCP equivalents |
| [azure-service-reference](wiki/concepts/azure-service-reference.md) | Azure services: what, when, pros and cons |
| [azure-scenario-framework](wiki/concepts/azure-scenario-framework.md) | Method, decision tree and pitfalls for Azure scenarios |
| [wireshark](wiki/concepts/wireshark.md) | Capture workflow, time formats, RTT vs server time, filters, tshark |

---

## Labs

| Lab | Description |
|-----|-------------|
| [k3s-lab](wiki/labs/k3s-lab.md) | ARM64 Ubuntu k3s cluster with Kubeshark, Elasticsearch, and Kibana, used as the hands-on reference for every lesson |
| [gcp-geolocation-lab](wiki/labs/gcp-geolocation-lab.md) | Cloud DNS geolocation routing policy for traffic steering |
| [GCP12 lab](wiki/labs/GCP12%20-%20Lab%20-%20Implement%20Private%20Google%20Access%20and%20Cloud%20NAT.md) | Private Google Access + Cloud NAT for a VM with no external IP, reached via IAP |
| [GCP19 lab](wiki/labs/GCP19%20-%20Lab%20-%20Implement%20a%20Hub-and-Spoke%20Network%20Using%20Network%20Connectivity%20Center.md) | Hub-and-spoke with Network Connectivity Center: two isolated VPCs connected as VPC spokes |
| [GCP28 lab](wiki/labs/GCP28%20-%20Lab%20-%20Configuring%20Traffic%20Blocklisting%20with%20Google%20Cloud%20Armor.md) | Cloud Armor blocklist of one client IP at Google's edge; verify with curl and policy logs |
| [GCP32 lab](wiki/labs/GCP32%20-%20Lab%20-%20Configuring%20VPC%20Firewalls.md) | Firewall rules end to end: implied rules, target tags, NAT'd external-IP ping, priority and egress |
| [GCP34 lab](wiki/labs/GCP34%20-%20Lab%20-%20Getting%20Started%20with%20Cloud%20IDS.md) | Detect with Cloud IDS, respond with a priority-1 firewall deny, verify with firewall logs |
| [GCP43 lab](wiki/labs/GCP43%20-%20Lab%20-%20Configuring%20Traffic%20Management%20with%20a%20Load%20Balancer.md) | Hands-on: regional internal ALB, proxy-only subnet, blue/green backend services, 70/30 weighted route rule |
| [GCP47 lab](wiki/labs/GCP47%20-%20Lab%20-%20Cloud%20Armor%20Edge%20Security%20Policies%20for%20Cloud%20CDN.md) | Hands-on GSP878: cache populated, origin deleted, deny-all edge policy 403, removed → 200 from cache (Age) |
| [GCP58 lab](wiki/labs/GCP58%20-%20Lab%20-%20Configuring%20Google%20Cloud%20HA%20VPN.md) | Hands-on: two VPCs, HA VPN gateways, 4 tunnels, BGP on 169.254/30s, global routing for region 2, tunnel failover |

---

## Certification Roadmap

```
Now      CompTIA Network+ N10-009 ── course complete, exam prep (PE01)
Parallel Wireshark 101 (in progress)  +  KCNA (in progress)
Next     Docker & Kubernetes Masterclass ─▶ CKA ─▶ AZ-500 ─▶ KCSA ─▶ CKS   (PCA anywhere after CKA)
Azure    AZ-900 ─▶ AZ-104 ─▶ AZ-500
AWS      Cloud Practitioner Essentials / AWS Fundamentals ─▶ CCP ─▶ AWS Cloud Solutions Architect (SAA)
Cisco    Network Fundamentals ─▶ CCNA 200-301 ─▶ Wireless Foundations · Network Automation · SD-WAN
Security Cybersecurity Operations Fundamentals (CyberOps 200-201 CBROPS)
Anytime  Google AI Professional Certificate
```

| Certification | Status |
|---------------|--------|
| CompTIA Network+ N10-009 | Course complete, exam prep |
| Google Cloud Networking (6-course program) | ✅ Complete |
| Wireshark 101: Packet Analysis Essentials (course) | In progress |
| Kubernetes and Cloud Native Associate (KCNA) | In progress |
| Certified Kubernetes Administrator (CKA) | Planned |
| Microsoft Azure Security Engineer (AZ-500) | Planned |
| Kubernetes and Cloud Native Security Associate (KCSA) | Planned |
| Certified Kubernetes Security Specialist (CKS) | Planned |
| Prometheus Certified Associate (PCA) | Planned |
| AWS Cloud Practitioner / Solutions Architect – Associate | Planned |
| Docker and Kubernetes Masterclass (Packt) | Planned |
| Microsoft Azure Fundamentals (AZ-900) / Azure Administrator (AZ-104) | Planned |
| AWS Fundamentals (AWS) | Planned |
| Cisco Network Fundamentals / CCNA 200-301 | Planned |
| Cisco Network Automation · Wireless Foundations · SD-WAN | Planned |
| Cisco CyberOps Associate (Cybersecurity Operations Fundamentals) | Planned |
| Google AI Professional Certificate | Planned |

Full list with Coursera links, providers, course counts and the exam each one prepares for: [wiki/certs/course-catalog.md](wiki/certs/course-catalog.md).

---

## Using the Vault

1. Open the repository folder as an **Obsidian vault**. Pages link to each other with `[[wiki links]]` using full file names, e.g. `[[L09 - Routing Technologies]]`.
2. Start from [wiki/index.md](wiki/index.md) (catalog) or [wiki/overview.md](wiki/overview.md) (status and roadmap).
3. **Add a lesson:** drop the transcript in `raw/transcripts/<track>/` and ask the coach to ingest it. The workflow in [CLAUDE.md](CLAUDE.md) creates the lesson page and updates the index, concept pages, cert page, log, and this README.
4. **Practice:** take a quiz from `wiki/quizzes/<course>/`, paste your answers for grading, and weak areas are logged automatically.

---

## License

The original notes, lesson pages, concept pages, quizzes, and practice exams in `wiki/` are licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0](LICENSE) (CC BY-NC-SA 4.0).

**Excluded:** third-party material in `raw/` (course transcripts and articles) remains the property of its original authors (Coursera course providers, CompTIA, Google Cloud, and others). It is kept only as private study reference and is **not** covered by this license. CompTIA, Network+, Google Cloud, AWS, Azure, Kubernetes, and other names are trademarks of their respective owners. This project is not affiliated with or endorsed by them.
