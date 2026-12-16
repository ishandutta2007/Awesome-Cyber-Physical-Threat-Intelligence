# Awesome-Cyber-Physical-Threat-Intelligence

## Top Cyber & Physical Threat Intelligence Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Threat Intelligence Platforms (TIP), STIX/TAXII Feeds, Attack Surface & Internet Scanning, OSINT & Geospatial/Physical Risk Fusion, and Automated IOC Enrichment*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Cyber & Physical Threat Intelligence**. These tools aggregate, normalize, correlate, and operationalize cyber Indicators of Compromise (IOCs), adversary TTPs (MITRE ATT&CK), dark web chatter, internet-exposed OT/ICS assets, and real-time physical/geopolitical security events across SOC, GSOC (Global Security Operations Center), and fusion teams.



**Examples** include Palantir Threat Intelligence, Recorded Future, Mandiant Threat Intelligence (Google Cloud), CrowdStrike Falcon Intelligence, Flashpoint, Anomali, ThreatConnect, VirusTotal, GreyNoise, and Shodan (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for Threat Intelligence Platforms (`OpenCTI`, `MISP`, `YETI`), internet-wide & attack-surface scanning (`ZMap`, `Masscan`, `Nuclei`, `Naabu`), SOAR & automated IOC enrichment (`IntelOwl`, `Shuffle`, `TheHive & Cortex`), and OSINT / physical-geospatial fusion (`SpiderFoot`, `Maltego / Maigret`, `OpenSanctions`, `Ushahidi`) — ideal for CTI analysts, SOC/GSOC engineers, and threat hunters building sovereign intelligence fusion platforms.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[OpenCTI (Filigran)](https://github.com)**  

  Leading modern open-source Threat Intelligence Platform built on STIX 2.1 standards featuring knowledge-graph link visualization, MITRE ATT&CK mapping, and 200+ connectors.



- **[MISP (Malware Information Sharing Platform)](https://github.com)**  

  Industry-standard open-source threat intelligence sharing platform for collecting, storing, correlating, and distributing structured cyber and physical threat indicators across communities.



- **[IntelOwl](https://github.com)**  

  Open-source threat intelligence management solution that queries 150+ external analyzers and local malware/OSINT tools in parallel from a single API to enrich IPs, domains, and files.



- **[Nuclei (ProjectDiscovery)](https://github.com)**  

  Fast, customizable YAML-template vulnerability and attack-surface scanner detecting exposed services, misconfigurations, and CVEs across cloud and on-prem assets.



- **[TheHive](https://github.com)** & **[Cortex](https://github.com)**  

  Scalable open-source Security Incident Response Platform paired with Cortex's observable analysis engine for automated IOC enrichment and case management.



- **[SpiderFoot](https://github.com)**  

  Automated open-source OSINT reconnaissance tool integrating 200+ modules to map attack surfaces, domains, IP blocks, leaked credentials, and organizational footprints.



- **[ZMap](https://github.com)** & **[Masscan](https://github.com)**  

  Ultra-high-speed open-source internet-wide network scanners capable of surveying the entire IPv4 address space for exposed ports and banners (open-source Shodan core).



- **[YETI (Your Everyday Threat Intelligence)](https://github.com)**  

  Open-source platform organizing observables, technical indicators, TTPs, and forensic intelligence with graph relationships and automated enrichment feeds.



- **[Shuffle SOAR](https://github.com)**  

  Open-source Security Orchestration, Automation, and Response (SOAR) platform automating IOC ingestion, MISP/OpenCTI lookups, and firewall/EDR blocking playbooks.



- **[Cuckoo / CAPEv2 Sandbox](https://github.com)**  

  Leading open-source automated malware analysis and dynamic behavioral sandbox extracting network IOCs, YARA matches, and C2 payloads from suspicious binaries.



- **[YARA (VirusTotal)](https://github.com)**  

  The foundational pattern-matching Swiss knife for malware researchers and CTI teams to identify, classify, and hunt malicious files and memory artifacts.



- **[Wazuh](https://github.com)**  

  Unified open-source XDR and SIEM platform correlating host/cloud telemetry with live threat intelligence feeds and MITRE ATT&CK detection rules.



- **[CrowdSec](https://github.com)**  

  Collaborative, open-source behavioral IPS and crowdsourced cyber threat intelligence network sharing real-time malicious IP reputation across peers (open-source GreyNoise/blocklist complement).



- **[Ushahidi Platform](https://github.com)**  

  Open-source crowdsourced crisis mapping and geospatial incident reporting platform used by humanitarian, civic, and physical security teams to track real-world events on live maps.



- **[OpenSanctions / yente](https://github.com)**  

  Open-source entity-matching API aggregating global sanctions lists, politically exposed persons (PEPs), and criminal watchlists for physical/corporate due diligence.



- **[Gephi](https://github.com)** & **[BloodHound](https://github.com)**  

  Open-source graph visualization and attack-path analysis engines for mapping adversary infrastructure clusters and Active Directory / Azure privilege escalation paths.



- **[Subfinder](https://github.com)** & **[Amass (OWASP)](https://github.com)**  

  In-depth open-source attack-surface mapping and passive DNS/certificate enumeration tools for continuous external asset discovery.



- **[TorBot / OnionSearch](https://github.com)**  

  Open-source dark-web OSINT crawler and intelligence gathering utility for monitoring hidden services, leaked paste sites, and threat actor mentions.



### Additional Strong Open-Source Options



- **[MITRE ATT&CK Navigator](https://github.com)** for visualizing adversary TTP coverage, defensive gaps, and threat group heatmaps.

- **[STIX2 & TAXII2 Python Libraries (OASIS Open)](https://github.com)** for programmatically serializing, validating, and exchanging structured cyber threat intelligence.

- **[Kepler.gl](https://github.com)** and **[Grafana Geomap](https://github.com)** for overlaying physical security alerts, AIS/ADS-B telemetry, and cyber attack origins on interactive geospatial maps.

- **[CERT-In / CISA KEV & NVD Feed Parsers](https://github.com)** for tracking actively exploited vulnerabilities alongside regional CERT advisories.

- Many community **MISP + OpenCTI + Sigma Rules** pipelines converting threat intelligence directly into SIEM/EDR detections.
