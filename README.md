![Awesome IT & Business Risk Management Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-IT-Business-Risk-Management

## 🌐 Top IT & Business Risk Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on GRC (Governance, Risk & Compliance), Continuous Cloud Risk & Vulnerability Posture, Business Impact Quantification & Compliance Automation*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **IT & Business Risk Management**. These systems identify, quantify, prioritize, and mitigate technical and operational risks across cloud infrastructure, applications, and business processes—connecting runtime vulnerability exposure and third-party vendor risks directly to business-impact scores, ISO 27001 / SOC 2 / NIST CSF / DORA frameworks, and automated audit workflows.



**Examples** include Dynatrace Business Risk Management, ServiceNow GRC, RSA Archer, LogicGate, OneTrust, AuditBoard, MetricStream, Vanta, Drata, and Wiz (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source GRC and enterprise risk management (`CISO Assistant`, `Eramba`, `SimpleRisk`, `MONARC`, `GovReady-Q`), runtime vulnerability and cloud security posture management (`Prowler`, `Trivy`, `Wazuh`, `OpenVAS`, `DefectDojo`, `OWASP Dependency-Track`), and Policy-as-Code / compliance auditing (`Steampipe + Powerpipe`, `Open Policy Agent`, `Cloud Custodian`, `OpenSCAP`) — ideal for CISOs, risk managers, GRC engineers, and SecOps architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global Governance, Risk, and Compliance (GRC) and IT/Business Risk Management market is estimated at **$51.4B–$56.7B in 2025–2026** (growing at ~10%–10.5% CAGR), driven by AI governance, continuous cloud compliance, and tightening regulatory mandates (DORA, NIS2, SEC cyber rules). At the macro level, the sector is **moderately fragmented** with over 1,700 distinct GRC products and no single vendor holding more than ~5% total share, though **private-equity and hyperscaler consolidation** is accelerating around well-funded platform leaders (e.g., Google's $32B acquisition of Wiz and Hg's $3B+ acquisition of AuditBoard).

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[ServiceNow GRC (Integrated Risk Management)](https://servicenow.com)** | Enterprise Governance, Risk, and Compliance suite connecting business risk registers, vendor risk, policy compliance, and continuous ITOM CMDB monitoring. | Starts at ~$50,000–$60,000/year base (~$125/operator/month for Standard, ~$250 for Professional, ~$375 for Enterprise) | No free tier or self-serve trial; guided enterprise PoC / sales demo only | ~$78B–$82B market cap (NYSE: NOW) |
| **[Wiz](https://wiz.io)** | Cloud-native application protection platform (CNAPP) graphing toxic combinations of vulnerabilities, IAM exposures, secrets, and network paths to prioritize true business risk. | Starts at ~$24,000/year (Wiz Essential for 100 workloads); Wiz Advanced ~$38,000/100 workloads/year | No free tier or self-serve trial; guided PoC / initial risk assessment with Wiz engineers | $32B acquisition by Google (>$1B ARR) |
| **[Dynatrace Business Risk Management (Application Security)](https://dynatrace.com)** | Runtime vulnerability and business-risk intelligence platform combining Davis AI topology, code-level reachability, and real-time business impact scores to prioritize critical exploits. | Starts at ~$13/month per 8 GiB host for Runtime Vulnerability Analytics (~$0.00225/memory-GiB-hour) + ~$7/month per host base platform | 15-day free trial (full observability & AppSec access; extendable to 30 days via marketplace/PoC); no permanent free tier | ~$10B–$15B enterprise value (~$2.18B TTM revenue, NYSE: DT) |
| **[OneTrust](https://onetrust.com)** | Trust intelligence platform uniting Third-Party Risk Management (TPRM), AI governance, privacy compliance (GDPR/DPDP), and IT risk assessments. | Starts at $10,000/year minimum contract floor (small/mid-market $10K–$40K/year) | No free tier or self-serve trial; sales-led demo & PoC only | $4.5B valuation (~$400M–$550M ARR) |
| **[Vanta](https://vanta.com)** | Trust management and compliance automation platform continuously monitoring SOC 2, ISO 27001, HIPAA, GDPR, and DORA controls with vendor risk management. | Starts at ~$14,000/year for Essentials (1–20 employees, 1 framework; ~$7,500–$12,000/year for seed startups) | No free tier or self-serve trial; guided sales demo & temporary PoC sandbox via sales | ~$4.15B valuation (~$300M ARR) |
| **[AuditBoard](https://auditboard.com)** | Connected risk and audit management cloud streamlining SOX compliance, internal audits, IT risk registers, and automated evidence collection. | Custom enterprise quote (mid-market/enterprise; unlimited stakeholder/light-user licenses often included) | No free tier or self-serve trial; formal demo & sales consultation only | $3B+ acquisition valuation by Hg (>$300M ARR) |
| **[Drata](https://drata.com)** | Continuous security and compliance platform automating control monitoring, risk register scoring, audit evidence collection, and vendor security reviews. | Starts at ~$7,500–$10,000+/year for Foundation/Essential (<50 employees, 1 framework; median ~$24K–$38K/year) | No free tier or self-serve trial; sales-led demo only | $2B valuation (~$328M total funding) |
| **[Archer Integrated Risk Management](https://archerirm.com)** | Enterprise GRC platform unifying IT & cyber risk management, operational resilience, third-party governance, regulatory compliance, and internal audit workflows. | Starts at ~$80,000/year for SaaS deployments (multi-module enterprise $200,000+/year) | No free tier or self-serve trial; scheduled vendor demo & PoC only | Private equity-backed (Cinven & Clearlake Capital; 1,300–1,500+ enterprise customers) |
| **[MetricStream](https://metricstream.com)** | Enterprise GRC and cyber risk quantification platform delivering continuous control monitoring, operational risk analytics, and regulatory compliance management. | Starts at ~$75,000/year (~$60,000/year per individual AWS Marketplace module) | No free tier or self-serve trial; customized demo & sales consultation only | ~$478M private valuation (~$135M–$310M est. ARR) |
| **[LogicGate Risk Cloud](https://logicgate.com)** | Agile no-code GRC platform enabling risk and compliance teams to quantify cyber risk (FAIR), manage vendor assessments, and automate control workflows. | Starts at ~$25,000–$40,000/year for mid-market (enterprise $50,000–$150,000+/year) | No free tier or self-serve trial; custom demo & quote via sales only | ~$49M–$59M est. ARR (~$156M–$166M total funding) |



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Trivy (`aquasecurity/trivy`)](https://github.com/aquasecurity/trivy)** [![GitHub Repo stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Apache-2.0 all-in-one security scanner identifying CVEs, misconfigurations, exposed secrets, and license risks across containers, Kubernetes clusters, IaC, and code repositories.

- **[Gitleaks (`gitleaks/gitleaks`)](https://github.com/gitleaks/gitleaks)** [![GitHub Repo stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  MIT-licensed SAST tool for detecting and preventing hardcoded secrets like passwords, API keys, and tokens in Git repositories and CI/CD pipelines.

- **[TruffleHog (`trufflesecurity/trufflehog`)](https://github.com/trufflesecurity/trufflehog)** [![GitHub Repo stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  AGPL-3.0 secret scanning engine finding, verifying, and analyzing leaked credentials across Git histories, cloud storage, and enterprise SaaS.

- **[osquery (`osquery/osquery`)](https://github.com/osquery/osquery)** [![GitHub Repo stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  Apache-2.0 / GPL-2.0 SQL-powered operating system instrumentation framework for endpoint visibility, compliance auditing, and threat hunting.

- **[Wazuh (`wazuh/wazuh`)](https://github.com/wazuh/wazuh)** [![GitHub Repo stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  GPL-2.0 unified open-source XDR and SIEM platform providing continuous vulnerability detection, CIS configuration assessment, file integrity monitoring, and regulatory compliance dashboards.

- **[Prowler (`prowler-cloud/prowler`)](https://github.com/prowler-cloud/prowler)** [![GitHub Repo stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Apache-2.0 open-source Cloud Security Posture Management (CSPM) tool executing hundreds of CIS, SOC 2, ISO 27001, NIST, HIPAA, and GDPR risk checks across AWS, Azure, GCP, and Kubernetes.

- **[Open Policy Agent - OPA (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF graduated Policy-as-Code engine enforcing automated risk and compliance guardrails across Kubernetes admission controllers, microservices, Terraform plans, and APIs.

- **[Kubescape (`kubescape/kubescape`)](https://github.com/kubescape/kubescape)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers)  
  CNCF Apache-2.0 Kubernetes security platform providing risk analysis, posture management (NSA-CISA, MITRE ATT&CK), and RBAC visualizer.

- **[Falco (`falcosecurity/falco`)](https://github.com/falcosecurity/falco)** [![GitHub Repo stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF graduated cloud-native runtime security tool detecting anomalous container, host, and Kubernetes activity in real time.

- **[Checkov (`bridgecrewio/checkov`)](https://github.com/bridgecrewio/checkov)** [![GitHub Repo stars](https://img.shields.io/github/stars/bridgecrewio/checkov?style=social&color=white)](https://github.com/bridgecrewio/checkov/stargazers)  
  Apache-2.0 static Infrastructure-as-Code risk scanning across OpenTofu/Terraform, Kubernetes, Helm, and Dockerfiles before deployment.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** [![GitHub Repo stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  AGPL-3.0 zero-ETL SQL engine paired with Powerpipe compliance benchmarks to query and score cloud, SaaS, and GitHub security risks against CIS, SOC 2, and NIST frameworks.

- **[Cloud Custodian (`cloud-custodian/cloud-custodian`)](https://github.com/cloud-custodian/cloud-custodian)** [![GitHub Repo stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers)  
  CNCF open-source cloud governance engine enforcing real-time YAML risk policies for encryption, public exposure, IAM least-privilege, and cost anomalies across AWS, Azure, and GCP.

- **[DefectDojo (`DefectDojo/django-DefectDojo`)](https://github.com/DefectDojo/django-DefectDojo)** [![GitHub Repo stars](https://img.shields.io/github/stars/DefectDojo/django-DefectDojo?style=social&color=white)](https://github.com/DefectDojo/django-DefectDojo/stargazers)  
  BSD-3-Clause open-source application vulnerability management and DevSecOps correlation platform aggregating findings from 150+ security scanners.

- **[OpenVAS / Greenbone Community Edition (`greenbone/openvas-scanner`)](https://github.com/greenbone/openvas-scanner)** [![GitHub Repo stars](https://img.shields.io/github/stars/greenbone/openvas-scanner?style=social&color=white)](https://github.com/greenbone/openvas-scanner/stargazers)  
  GPL-2.0 comprehensive network vulnerability scanning framework identifying unpatched services, misconfigurations, and network-level security risks across enterprise hosts.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub Repo stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  AGPL-3.0 one-stop open-source GRC and business risk management platform supporting ISO 27001, SOC 2, NIST CSF, DORA, and GDPR frameworks, risk scenarios, and compliance audits.

- **[OWASP Dependency-Track (`DependencyTrack/dependency-track`)](https://github.com/DependencyTrack/dependency-track)** [![GitHub Repo stars](https://img.shields.io/github/stars/DependencyTrack/dependency-track?style=social&color=white)](https://github.com/DependencyTrack/dependency-track/stargazers)  
  Apache-2.0 intelligent Component Analysis platform ingesting CycloneDX/SPDX SBOMs across enterprise portfolios to continuously monitor software supply-chain risk.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com/cartography-cncf/cartography)** [![GitHub Repo stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers)  
  CNCF sandbox Apache-2.0 infrastructure security graph tool (Wiz graph alternative) consolidating cloud assets, IAM identities, and vulnerabilities into Neo4j to expose attack paths.

- **[BloodHound Community Edition (`SpecterOps/BloodHound`)](https://github.com/SpecterOps/BloodHound)** [![GitHub Repo stars](https://img.shields.io/github/stars/SpecterOps/BloodHound?style=social&color=white)](https://github.com/SpecterOps/BloodHound/stargazers)  
  Apache-2.0 identity attack-path analysis platform uncovering hidden privilege-escalation risks in Active Directory and Azure.

- **[OpenSCAP (`OpenSCAP/openscap`)](https://github.com/OpenSCAP/openscap)** [![GitHub Repo stars](https://img.shields.io/github/stars/OpenSCAP/openscap?style=social&color=white)](https://github.com/OpenSCAP/openscap/stargazers)  
  LGPL-2.1 NIST-certified Security Content Automation Protocol (SCAP) toolkit auditing servers and containers against CIS, DISA STIG, and PCI-DSS risk baselines.

- **[Comply (`strongdm/comply`)](https://github.com/strongdm/comply)** [![GitHub Repo stars](https://img.shields.io/github/stars/strongdm/comply?style=social&color=white)](https://github.com/strongdm/comply/stargazers)  
  Apache-2.0 policy generator and compliance automation toolkit turning Markdown policies and YAML procedures into auditor-ready SOC 2 and ISO 27001 risk documentation.

- **[NIST OSCAL Tools (`usnistgov/OSCAL`)](https://github.com/usnistgov/OSCAL)** [![GitHub Repo stars](https://img.shields.io/github/stars/usnistgov/OSCAL?style=social&color=white)](https://github.com/usnistgov/OSCAL/stargazers)  
  Machine-readable XML/JSON/YAML schemas standardizing risk catalogs, security controls, and continuous assessment results.

- **[GovReady-Q (`GovReady/govready-q`)](https://github.com/GovReady/govready-q)** [![GitHub Repo stars](https://img.shields.io/github/stars/GovReady/govready-q?style=social&color=white)](https://github.com/GovReady/govready-q/stargazers)  
  AGPL-3.0 OSCAL-native GRC compliance automation platform streamlining system security plans, risk assessments, and Authority to Operate (ATO) documentation.

- **[SimpleRisk Core (`simplerisk/bundles`)](https://github.com/simplerisk/bundles)** [![GitHub Repo stars](https://img.shields.io/github/stars/simplerisk/bundles?style=social&color=white)](https://github.com/simplerisk/bundles/stargazers)  
  MPL-2.0 open-source risk management platform enabling teams to log, score, prioritize, and track mitigation plans across IT, operational, and business risks.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IT-Business-Risk-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IT-Business-Risk-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-IT-Business-Risk-Management**! 🙏  
If you found this list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security, GRC, and engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Keep descriptions factual and link to official sites or repositories.

## ⚠️ Disclaimer

This list is for informational purposes only. Pricing, valuations, and Stars_Counts are subject to change over time.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-IT-Business-Risk-Management&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-IT-Business-Risk-Management_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-IT-Business-Risk-Management_growth.svg">
  </picture>
</a>
