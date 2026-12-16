![Awesome Cyber-Physical Threat Intelligence Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cyber-Physical-Threat-Intelligence/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Cyber-Physical Threat Intelligence

> **Curated List of SaaS Threat Intelligence Platforms & Open-Source Cyber-Physical Security Projects**  
> *Focused on Threat Intelligence Platforms (TIP), STIX/TAXII Feeds, Attack Surface & Internet Scanning, OSINT & Geospatial/Physical Risk Fusion, and Automated IOC Enrichment.*  
> **Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Cyber & Physical Threat Intelligence (CTI / GSOC)**. These tools aggregate, normalize, correlate, and operationalize cyber Indicators of Compromise (IOCs), adversary TTPs (MITRE ATT&CK), dark web chatter, internet-exposed OT/ICS assets, and real-time physical/geopolitical security events across SOC, GSOC (Global Security Operations Center), and fusion teams.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Cyber & Physical Threat Intelligence** market is estimated at **$15B–$20B+ annually** (spanning CTI platforms, attack-surface management, and physical/geopolitical risk intelligence) and continues to grow rapidly as organizations unify SOC and GSOC operations. The sector is **moderately concentrated at the enterprise tier**—anchored by hyperscalers and platform leaders like Google (Alphabet), Palantir, and CrowdStrike—while remaining **fragmented across specialized niches** such as dark-web monitoring, internet-wide scanning, and real-time physical crisis alerting.

---

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Threat Intelligence (Mandiant & VirusTotal)](https://google.com)** | Unified front-line incident response intelligence, nation-state adversary tracking, and global malware/file/URL crowdsourced telemetry engine. | GTI Standard starts at ~$75,000/yr; VirusTotal Enterprise starts at ~$10,000–$25,000/yr | VirusTotal Free Public API (non-commercial): 500 requests/day, 4 requests/min, 650 MB max file size | ~$402.8B annual revenue (Alphabet Inc.; TTM >$471B) |
| **[Palantir Threat Intelligence (Foundry / Gotham)](https://palantir.com)** | Enterprise cyber-physical intelligence fusion platform uniting telemetry, STIX/TAXII threat feeds, geospatial mapping, and ontology-driven link analysis across SOC and GSOC teams. | Foundry starts at ~£66,000/server core/yr; Gotham starts at ~$7,300/server core/mo (6-mo min) | No free tier or self-serve free trial; paid enterprise/gov pilots only (custom-scoped) | ~$4.48B FY25 revenue (TTM ~$7.3B); ~$380B–$435B market cap |
| **[CrowdStrike Falcon Adversary Intelligence](https://crowdstrike.com)** | Automated threat intelligence platform delivering adversary attribution, malware sandboxing, IOC APIs, and proactive threat hunting integrated with Falcon EDR. | Falcon Go starts at $59.99/device/yr ($7.99/mo, up to 100 devices); Adversary Intelligence via Enterprise/Flex | 15-day free trial for Falcon platform (no credit card required) | ~$6.2B+ ARR; ~$230B–$245B market cap |
| **[Dataminr Pulse](https://dataminr.com)** | Real-time AI event detection platform alerting corporate security and GSOC teams to breaking physical crises, infrastructure disruptions, and cyber incidents. | Starts at $15,000/yr (baseline enterprise package) | No self-serve free trial; custom enterprise demos and PoCs via sales | ~$200M–$205M ARR; $4.1B valuation |
| **[Recorded Future](https://recordedfuture.com)** | Real-time Intelligence Cloud correlating open web, dark web, technical telemetry, and geopolitical/physical risk signals into automated threat scores and alerts. | Starts at ~$40,000–$60,000/yr (single module, unlimited users) | No self-serve free trial; scheduled demos and custom PoCs via sales | ~$300M ARR; acquired by Mastercard for $2.65B |
| **[Anomali ThreatStream](https://anomali.com)** | AI-powered Security Operations and Threat Intelligence Platform aggregating global STIX/TAXII feeds with automated SIEM/EDR/firewall operationalization. | Starts at ~$40,000+/yr (custom enterprise quote based on ingestion & modules) | No self-serve free trial; live demo and guided PoC via sales | ~$64M est. revenue; ~$240M–$315M est. valuation |
| **[ThreatConnect](https://threatconnect.com)** | Risk-quantified Threat Intelligence Operations (TI Ops) and SOAR platform uniting MITRE ATT&CK mapping, analyst workbenches, and automated response playbooks. | Starts at ~$25,000+/yr (custom quote by analyst seats, TIP/SOAR modules & feeds) | No self-serve free trial; custom product demo via sales | ~$26M–$50M est. revenue; acquired by Dataminr for $290M |
| **[Flashpoint](https://flashpoint.io)** | Cyber and physical threat intelligence platform combining illicit community monitoring, vulnerability intelligence, and real-time physical security alerts for executive protection and GSOCs. | Starts at ~$10,000–$20,000+/yr per module (e.g., Ignite / VulnDB) | No self-serve free trial; tailored demo and PoC evaluation via sales | ~$100M+ est. revenue (private, valuation undisclosed) |
| **[GreyNoise](https://greynoise.io)** | Internet background-noise intelligence platform distinguishing opportunistic mass-scanners from targeted attacks to cut SOC alert fatigue. | Starts at ~$10,000+/yr (Standard/Advanced/Elite tiers) | Free Community Tier: 50 searches/week, 8-hr data freshness, 10-day lookback, 3 alerts, 1 blocklist (business email required for API) | ~$11M–$12.5M est. revenue; ~$60M valuation |
| **[Shodan](https://shodan.io)** | Internet-wide search engine for discovering internet-connected servers, webcams, routers, and exposed Industrial Control Systems (ICS/SCADA) across physical infrastructure. | $49 one-time (Membership); paid API plans start at $69/mo (Freelancer) | Free Account/API: heavily restricted search queries, limited result paging, no bulk downloads (students get free Membership) | Bootstrapped private company (est. <$10M revenue) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[Maigret](https://github.com/soxoj/maigret)** [![GitHub_Stars](https://img.shields.io/github/stars/soxoj/maigret?style=social&color=white)](https://github.com/soxoj/maigret/stargazers)  
  Powerful OSINT tool to collect dossiers on persons by username across thousands of sites for threat actor and identity investigations.

- **[Nuclei (ProjectDiscovery)](https://github.com/projectdiscovery/nuclei)** [![GitHub_Stars](https://img.shields.io/github/stars/projectdiscovery/nuclei?style=social&color=white)](https://github.com/projectdiscovery/nuclei/stargazers)  
  Fast, customizable YAML-template vulnerability and attack-surface scanner detecting exposed services, misconfigurations, and CVEs across cloud and on-prem assets.

- **[Masscan](https://github.com/robertdavidgraham/masscan)** [![GitHub_Stars](https://img.shields.io/github/stars/robertdavidgraham/masscan?style=social&color=white)](https://github.com/robertdavidgraham/masscan/stargazers)  
  Ultra-high-speed asynchronous internet-wide port scanner capable of surveying the entire IPv4 address space in minutes.

- **[SpiderFoot](https://github.com/smicallef/spiderfoot)** [![GitHub_Stars](https://img.shields.io/github/stars/smicallef/spiderfoot?style=social&color=white)](https://github.com/smicallef/spiderfoot/stargazers)  
  Automated open-source OSINT reconnaissance tool integrating 200+ modules to map attack surfaces, domains, IP blocks, leaked credentials, and organizational footprints.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform correlating host/cloud telemetry with live threat intelligence feeds and MITRE ATT&CK detection rules.

- **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Collaborative, open-source behavioral IPS and crowdsourced cyber threat intelligence network sharing real-time malicious IP reputation across peers.

- **[Amass (OWASP)](https://github.com/owasp-amass/amass)** [![GitHub_Stars](https://img.shields.io/github/stars/owasp-amass/amass?style=social&color=white)](https://github.com/owasp-amass/amass/stargazers)  
  In-depth open-source attack-surface mapping and external asset discovery engine using OSINT, passive DNS, and certificate enumeration.

- **[Subfinder (ProjectDiscovery)](https://github.com/projectdiscovery/subfinder)** [![GitHub_Stars](https://img.shields.io/github/stars/projectdiscovery/subfinder?style=social&color=white)](https://github.com/projectdiscovery/subfinder/stargazers)  
  Fast passive subdomain discovery tool for continuous external attack-surface monitoring.

- **[Kepler.gl](https://github.com/keplergl/kepler.gl)** [![GitHub_Stars](https://img.shields.io/github/stars/keplergl/kepler.gl?style=social&color=white)](https://github.com/keplergl/kepler.gl/stargazers)  
  High-performance geospatial analysis and visualization tool for overlaying physical security alerts, AIS/ADS-B telemetry, and cyber attack origins on interactive maps.

- **[Sigma](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic and open signature format for SIEMs, enabling threat intelligence teams to share portable detection rules across platforms.

- **[BloodHound](https://github.com/BloodHoundAD/BloodHound)** [![GitHub_Stars](https://img.shields.io/github/stars/BloodHoundAD/BloodHound?style=social&color=white)](https://github.com/BloodHoundAD/BloodHound/stargazers)  
  Graph-based attack-path analysis engine for mapping Active Directory and Azure privilege escalation paths.

- **[OpenCTI (Filigran)](https://github.com/OpenCTI-Platform/opencti)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers)  
  Leading modern open-source Threat Intelligence Platform built on STIX 2.1 standards featuring knowledge-graph link visualization, MITRE ATT&CK mapping, and 200+ connectors.

- **[YARA (VirusTotal)](https://github.com/VirusTotal/yara)** [![GitHub_Stars](https://img.shields.io/github/stars/VirusTotal/yara?style=social&color=white)](https://github.com/VirusTotal/yara/stargazers)  
  The foundational pattern-matching Swiss knife for malware researchers and CTI teams to identify, classify, and hunt malicious files and memory artifacts.

- **[MISP (Malware Information Sharing Platform)](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Industry-standard open-source threat intelligence sharing platform for collecting, storing, correlating, and distributing structured cyber and physical threat indicators across communities.

- **[Gephi](https://github.com/gephi/gephi)** [![GitHub_Stars](https://img.shields.io/github/stars/gephi/gephi?style=social&color=white)](https://github.com/gephi/gephi/stargazers)  
  Open-source network and graph visualization platform for mapping adversary infrastructure clusters, social networks, and financial flows.

- **[ZMap](https://github.com/zmap/zmap)** [![GitHub_Stars](https://img.shields.io/github/stars/zmap/zmap?style=social&color=white)](https://github.com/zmap/zmap/stargazers)  
  Fast single-packet network scanner designed for internet-wide research and exposed-infrastructure surveys.

- **[Naabu (ProjectDiscovery)](https://github.com/projectdiscovery/naabu)** [![GitHub_Stars](https://img.shields.io/github/stars/projectdiscovery/naabu?style=social&color=white)](https://github.com/projectdiscovery/naabu/stargazers)  
  Fast port scanner written in Go with a focus on reliability and simplicity for attack-surface enumeration.

- **[TorBot](https://github.com/DedSecInside/TorBot)** [![GitHub_Stars](https://img.shields.io/github/stars/DedSecInside/TorBot?style=social&color=white)](https://github.com/DedSecInside/TorBot/stargazers)  
  Open-source dark-web OSINT crawler and intelligence gathering utility for monitoring hidden services and threat actor mentions.

- **[IntelOwl](https://github.com/intelowlproject/IntelOwl)** [![GitHub_Stars](https://img.shields.io/github/stars/intelowlproject/IntelOwl?style=social&color=white)](https://github.com/intelowlproject/IntelOwl/stargazers)  
  Open-source threat intelligence management solution that queries 150+ external analyzers and local malware/OSINT tools in parallel from a single API to enrich IPs, domains, and files.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) tool for rapid threat hunting at scale.

- **[TheHive](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable open-source Security Incident Response Platform (SIRP) for collaborative case management and automated IOC enrichment.

- **[CAPEv2 Sandbox](https://github.com/kevoreilly/CAPEv2)** [![GitHub_Stars](https://img.shields.io/github/stars/kevoreilly/CAPEv2?style=social&color=white)](https://github.com/kevoreilly/CAPEv2/stargazers)  
  Leading open-source automated malware analysis and dynamic behavioral sandbox extracting network IOCs, YARA matches, and C2 payloads.

- **[MITRE ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator)** [![GitHub_Stars](https://img.shields.io/github/stars/mitre-attack/attack-navigator?style=social&color=white)](https://github.com/mitre-attack/attack-navigator/stargazers)  
  Interactive web app for visualizing adversary TTP coverage, defensive gaps, and threat group heatmaps.

- **[Shuffle SOAR](https://github.com/Shuffle/Shuffle)** [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  Open-source Security Orchestration, Automation, and Response (SOAR) platform automating IOC ingestion, MISP/OpenCTI lookups, and firewall/EDR blocking playbooks.

- **[YETI (Your Everyday Threat Intelligence)](https://github.com/yeti-platform/yeti)** [![GitHub_Stars](https://img.shields.io/github/stars/yeti-platform/yeti?style=social&color=white)](https://github.com/yeti-platform/yeti/stargazers)  
  Open-source platform organizing observables, technical indicators, TTPs, and forensic intelligence with graph relationships and automated enrichment feeds.

- **[Ushahidi Platform](https://github.com/ushahidi/platform)** [![GitHub_Stars](https://img.shields.io/github/stars/ushahidi/platform?style=social&color=white)](https://github.com/ushahidi/platform/stargazers)  
  Open-source crowdsourced crisis mapping and geospatial incident reporting platform used by humanitarian, civic, and physical security teams to track real-world events on live maps.

- **[OpenSanctions / yente](https://github.com/opensanctions/yente)** [![GitHub_Stars](https://img.shields.io/github/stars/opensanctions/yente?style=social&color=white)](https://github.com/opensanctions/yente/stargazers)  
  Open-source entity-matching API aggregating global sanctions lists, politically exposed persons (PEPs), and criminal watchlists for physical/corporate due diligence.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cyber-Physical-Threat-Intelligence&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cyber-Physical-Threat-Intelligence&type=date&legend=top-left)

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Keep descriptions factual, include official links, and ensure open-source projects include their GitHub repository URL.

---

## 💖 Support

Thank you for exploring **Awesome Cyber-Physical Threat Intelligence**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize for your SOC/GSOC team
- 📢 **Share** it with fellow CTI analysts and security engineers
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)
