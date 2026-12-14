# Cybersecurity & VAPT Tools Collection

A practical, categorized collection of cybersecurity tools, browser
extensions, standards, and reference resources for **OSINT, Web VAPT,
API security, Mobile security, Network testing, Infrastructure, Cloud,
and DevSecOps**.

Use this repository as a quick reference to find a tool, understand what
it does, and open its official website or GitHub repository.

> \[!IMPORTANT\] **Authorized use only:** Use these tools only on
> systems you own or have explicit written permission to assess. Follow
> the approved scope, rules of engagement, testing windows, and rate
> limits. Avoid destructive testing or actions that could affect
> availability or data.

------------------------------------------------------------------------

## Table of Contents

- [1. VAPT Workflow](#1-vapt-workflow)
- [2. Methodologies and Standards](#2-methodologies-and-standards)
- [3. OSINT and Reconnaissance](#3-osint-and-reconnaissance)
- [4. Domain, DNS and Subdomain
  Enumeration](#4-domain-dns-and-subdomain-enumeration)
- [5. Network Discovery and Traffic
  Analysis](#5-network-discovery-and-traffic-analysis)
- [6. Web Fingerprinting and Content
  Discovery](#6-web-fingerprinting-and-content-discovery)
- [7. Web Application Security
  Testing](#7-web-application-security-testing)
- [8. API Security Testing](#8-api-security-testing)
- [9. Mobile Application Security
  Testing](#9-mobile-application-security-testing)
- [10. Vulnerability Assessment](#10-vulnerability-assessment)
- [11. Windows, Linux and Active
  Directory](#11-windows-linux-and-active-directory)
- [12. Cloud, Containers and
  DevSecOps](#12-cloud-containers-and-devsecops)
- [13. Browser Extensions and Burp
  Extensions](#13-browser-extensions-and-burp-extensions)
- [14. Wireless Security and Network
  Monitoring](#14-wireless-security-and-network-monitoring)
- [15. Reporting and Vulnerability
  Management](#15-reporting-and-vulnerability-management)
- [16. Useful Reference Websites](#16-useful-reference-websites)

------------------------------------------------------------------------

## 1. VAPT Workflow

The categories below broadly follow a common assessment workflow. The
exact order may change depending on the engagement and its scope.

| Step | Activity                       | Purpose                                                         |
|-----:|--------------------------------|-----------------------------------------------------------------|
|    1 | Planning and scoping           | Confirm authorization, scope, exclusions and test windows       |
|    2 | OSINT and reconnaissance       | Collect publicly available information                          |
|    3 | Asset discovery                | Identify domains, hosts, services and exposed assets            |
|    4 | Fingerprinting and enumeration | Identify technologies, versions, routes and endpoints           |
|    5 | Vulnerability assessment       | Identify potential weaknesses and misconfigurations             |
|    6 | Manual security testing        | Validate security controls and application behavior             |
|    7 | Infrastructure assessment      | Review hosts, identity systems, networks and cloud environments |
|    8 | Finding validation             | Confirm impact safely and collect evidence                      |
|    9 | Reporting and retesting        | Document risk, remediation and retest results                   |

## 2. Methodologies and Standards

Use these references to plan testing and understand what should be
assessed. They are guides and standards, not scanning tools.

| Tool / Resource    | Description                                                    | Official Link                                                                        |
|--------------------|----------------------------------------------------------------|--------------------------------------------------------------------------------------|
| OWASP WSTG         | Web application security testing guide and test cases          | [Website](https://owasp.org/www-project-web-security-testing-guide/)                 |
| OWASP ASVS         | Application security verification requirements                 | [Website](https://owasp.org/www-project-application-security-verification-standard/) |
| OWASP API Security | API security risks and testing guidance                        | [Website](https://owasp.org/www-project-api-security/)                               |
| OWASP MASTG        | Mobile application security testing guide                      | [Website](https://mas.owasp.org/)                                                    |
| PTES               | Penetration Testing Execution Standard                         | [Website](http://www.pentest-standard.org/)                                          |
| NIST SP 800-115    | Technical guide to information security testing and assessment | [Website](https://csrc.nist.gov/pubs/sp/800/115/final)                               |
| MITRE ATT&CK       | Knowledge base of adversary tactics and techniques             | [Website](https://attack.mitre.org/)                                                 |
| CVE                | Public identifiers for known cybersecurity vulnerabilities     | [Website](https://www.cve.org/)                                                      |
| NVD                | Vulnerability database with references and CVSS information    | [Website](https://nvd.nist.gov/)                                                     |

## 3. OSINT and Reconnaissance

Find publicly available information about domains, organizations,
certificates, email infrastructure and internet-facing assets.

| Tool Name            | Description                                                                       | Official Link                                      |
|----------------------|-----------------------------------------------------------------------------------|----------------------------------------------------|
| Shodan               | Search engine for internet-connected devices and services                         | [Website](https://www.shodan.io/)                  |
| Censys               | Search and analyze internet-facing hosts, services and certificates               | [Website](https://search.censys.io/)               |
| theHarvester         | Collect publicly available email addresses, hosts and domain information          | [GitHub](https://github.com/laramies/theHarvester) |
| SpiderFoot           | Automate OSINT collection and correlate public information                        | [GitHub](https://github.com/smicallef/spiderfoot)  |
| Maltego              | Visualize relationships between domains, people, organizations and infrastructure | [Website](https://www.maltego.com/)                |
| UserSearch           | Username, email and phone research across public and premium data in one platform | [Website](https://usersearch.com/)                 |
| Recon-ng             | Modular framework for web reconnaissance                                          | [GitHub](https://github.com/lanmaster53/recon-ng)  |
| OSINT Framework      | Directory of OSINT tools and resources                                            | [Website](https://osintframework.com/)             |
| ICANN Lookup (WHOIS) | Look up domain registration information where available                           | [Website](https://lookup.icann.org/)               |
| MXToolbox            | Check MX, DNS, SPF, DKIM, DMARC and mail-server records                           | [Website](https://mxtoolbox.com/)                  |
| crt.sh               | Search public Certificate Transparency logs                                       | [Website](https://crt.sh/)                         |
| DNSDumpster          | Explore DNS records and domain infrastructure                                     | [Website](https://dnsdumpster.com/)                |
| SecurityTrails       | Domain, DNS and historical DNS intelligence                                       | [Website](https://securitytrails.com/)             |

UserSearch: some username searches need no account; full access requires
an account, and premium data is paid.

## 4. Domain, DNS and Subdomain Enumeration

Discover domains and subdomains, inspect DNS records, and verify assets
that are within the approved scope.

| Tool Name   | Description                                | Official Link                                           |
|-------------|--------------------------------------------|---------------------------------------------------------|
| OWASP Amass | Attack surface mapping and asset discovery | [GitHub](https://github.com/owasp-amass/amass)          |
| Subfinder   | Passive subdomain discovery                | [GitHub](https://github.com/projectdiscovery/subfinder) |
| Assetfinder | Discover related domains and subdomains    | [GitHub](https://github.com/tomnomnom/assetfinder)      |
| dnsx        | DNS record resolution and analysis         | [GitHub](https://github.com/projectdiscovery/dnsx)      |
| dig / BIND  | Query and inspect DNS records              | [Website](https://www.isc.org/bind/)                    |
| dnsrecon    | DNS reconnaissance and assessment          | [GitHub](https://github.com/darkoperator/dnsrecon)      |
| Fierce      | DNS reconnaissance utility                 | [GitHub](https://github.com/mschwager/fierce)           |

## 5. Network Discovery and Traffic Analysis

Discover hosts and services, inspect network traffic, and review network
security configurations.

| Tool Name   | Description                                                          | Official Link                                                |
|-------------|----------------------------------------------------------------------|--------------------------------------------------------------|
| Nmap        | Network discovery, port scanning and service identification          | [Website](https://nmap.org/)                                 |
| Ncat        | Network connection and troubleshooting utility from the Nmap project | [Website](https://nmap.org/ncat/)                            |
| Wireshark   | Capture and analyze network packets using a graphical interface      | [Website](https://www.wireshark.org/)                        |
| tcpdump     | Command-line packet capture and filtering                            | [Website](https://www.tcpdump.org/)                          |
| RustScan    | Fast port discovery tool that can integrate with Nmap                | [GitHub](https://github.com/RustScan/RustScan)               |
| Masscan     | High-speed port scanner; use only with carefully defined scope       | [GitHub](https://github.com/robertdavidgraham/masscan)       |
| Netdiscover | Discover hosts on local networks                                     | [GitHub](https://github.com/netdiscover-scanner/netdiscover) |
| OpenSSL     | TLS, certificate and cryptographic diagnostics                       | [Website](https://www.openssl.org/)                          |
| testssl.sh  | Assess SSL/TLS protocols and configuration                           | [GitHub](https://github.com/testssl/testssl.sh)              |
| Zeek        | Network security monitoring and protocol analysis                    | [Website](https://zeek.org/)                                 |

## 6. Web Fingerprinting and Content Discovery

Identify web technologies and map accessible routes, files and
endpoints. Keep automated discovery within the agreed scope and request
limits.

| Tool Name   | Description                                                   | Official Link                                        |
|-------------|---------------------------------------------------------------|------------------------------------------------------|
| Wappalyzer  | Identify website technologies, frameworks, CMSs and libraries | [Website](https://www.wappalyzer.com/)               |
| WhatWeb     | Identify website technologies and server components           | [GitHub](https://github.com/urbanadventurer/WhatWeb) |
| httpx       | Probe HTTP services and collect web metadata                  | [GitHub](https://github.com/projectdiscovery/httpx)  |
| Katana      | Web crawler for endpoint and link discovery                   | [GitHub](https://github.com/projectdiscovery/katana) |
| FFUF        | Web content discovery and fuzzing utility                     | [GitHub](https://github.com/ffuf/ffuf)               |
| Feroxbuster | Web content discovery tool                                    | [GitHub](https://github.com/epi052/feroxbuster)      |
| Gobuster    | Directory, DNS and virtual-host enumeration                   | [GitHub](https://github.com/OJ/gobuster)             |
| dirsearch   | Discover web directories and files                            | [GitHub](https://github.com/maurosoria/dirsearch)    |

## 7. Web Application Security Testing

Tools for manual testing, request inspection and identifying common web
application vulnerabilities.

| Tool Name  | Description                                                                                       | Official Link                                            |
|------------|---------------------------------------------------------------------------------------------------|----------------------------------------------------------|
| Burp Suite | Intercept, inspect and modify HTTP requests and responses; supports manual testing and extensions | [Website](https://portswigger.net/burp)                  |
| OWASP ZAP  | Open-source web application testing proxy and scanner                                             | [Website](https://www.zaproxy.org/)                      |
| Nikto      | Check web servers for known issues and risky configurations                                       | [GitHub](https://github.com/sullo/nikto)                 |
| Nuclei     | Template-based detection of known vulnerabilities and exposures                                   | [GitHub](https://github.com/projectdiscovery/nuclei)     |
| sqlmap     | Automated SQL injection detection and validation                                                  | [Website](https://sqlmap.org/)                           |
| Dalfox     | XSS analysis and testing utility                                                                  | [GitHub](https://github.com/hahwul/dalfox)               |
| WPScan     | WordPress security assessment                                                                     | [Website](https://wpscan.com/)                           |
| WAFW00F    | Identify web application firewall technologies                                                    | [GitHub](https://github.com/EnableSecurity/wafw00f)      |
| Commix     | Automated command-injection assessment                                                            | [GitHub](https://github.com/commixproject/commix)        |
| Retire.js  | Identify potentially vulnerable JavaScript libraries                                              | [Website](https://retirejs.github.io/retire.js/)         |
| Arjun      | Discover HTTP parameters                                                                          | [GitHub](https://github.com/s0md3v/Arjun)                |
| Interactsh | Out-of-band application security testing service and client                                       | [GitHub](https://github.com/projectdiscovery/interactsh) |

## 8. API Security Testing

Tools for testing REST, SOAP and GraphQL APIs, validating schemas and
reviewing API behavior.

| Tool Name       | Description                                            | Official Link                                          |
|-----------------|--------------------------------------------------------|--------------------------------------------------------|
| Postman         | Create, send and organize API requests and collections | [Website](https://www.postman.com/)                    |
| Insomnia        | Test REST, GraphQL and other API requests              | [Website](https://insomnia.rest/)                      |
| Swagger Editor  | Create and validate OpenAPI specifications             | [Website](https://editor.swagger.io/)                  |
| Schemathesis    | Schema-based automated API testing                     | [GitHub](https://github.com/schemathesis/schemathesis) |
| 42Crunch        | API contract auditing and security testing products    | [Website](https://42crunch.com/)                       |
| Kiterunner      | API route and endpoint discovery                       | [GitHub](https://github.com/assetnote/kiterunner)      |
| GraphQL Voyager | Visualize GraphQL schema relationships                 | [GitHub](https://github.com/APIs-guru/graphql-voyager) |
| InQL            | GraphQL security testing extension for Burp Suite      | [GitHub](https://github.com/doyensec/inql)             |

**API security topics to know:** Broken Object Level Authorization
(BOLA), broken authentication, broken function-level authorization, mass
assignment, excessive data exposure, rate limiting, JWT security,
GraphQL access control and input validation.

Reference: [OWASP API
Security](https://owasp.org/www-project-api-security/).

## 9. Mobile Application Security Testing

Tools for Android and iOS application analysis, reverse engineering,
runtime inspection and traffic testing.

| Tool Name                  | Description                                             | Official Link                                                      |
|----------------------------|---------------------------------------------------------|--------------------------------------------------------------------|
| MobSF                      | Automated Android and iOS application security analysis | [GitHub](https://github.com/MobSF/Mobile-Security-Framework-MobSF) |
| JADX                       | Decompile Android DEX files into readable Java source   | [GitHub](https://github.com/skylot/jadx)                           |
| Apktool                    | Decode and inspect Android APK resources                | [Website](https://apktool.org/)                                    |
| Android Debug Bridge (ADB) | Android device and application management utility       | [Website](https://developer.android.com/tools/adb)                 |
| Frida                      | Dynamic instrumentation toolkit for runtime analysis    | [Website](https://frida.re/)                                       |
| Objection                  | Runtime mobile application exploration toolkit          | [GitHub](https://github.com/sensepost/objection)                   |
| Ghidra                     | Reverse engineering and binary analysis framework       | [Website](https://ghidra-sre.org/)                                 |
| Radare2                    | Binary analysis and reverse engineering framework       | [GitHub](https://github.com/radareorg/radare2)                     |
| idb                        | iOS application security assessment toolkit             | [GitHub](https://github.com/danielpaulus/Idb)                      |
| mitmproxy                  | Inspect and analyze HTTP(S) traffic from test devices   | [Website](https://mitmproxy.org/)                                  |

Reference: [OWASP MASTG Tools](https://mas.owasp.org/MASTG/tools/).

## 10. Vulnerability Assessment

Identify known vulnerabilities, missing patches and insecure
configurations across authorized assets.

| Tool Name           | Description                                                             | Official Link                                                        |
|---------------------|-------------------------------------------------------------------------|----------------------------------------------------------------------|
| Nessus              | Vulnerability and configuration assessment                              | [Website](https://www.tenable.com/products/nessus)                   |
| Nessus Essentials   | Entry-level Nessus offering; check current eligibility and usage limits | [Website](https://www.tenable.com/products/nessus/nessus-essentials) |
| Greenbone / OpenVAS | Open-source vulnerability management and scanning                       | [Website](https://www.greenbone.net/en/)                             |
| Qualys              | Cloud-based vulnerability and asset management platform                 | [Website](https://www.qualys.com/)                                   |
| Rapid7 InsightVM    | Vulnerability risk management                                           | [Website](https://www.rapid7.com/products/insightvm/)                |
| Lynis               | Linux, Unix and macOS security auditing                                 | [GitHub](https://github.com/CISOfy/lynis)                            |
| CIS-CAT             | Assess system configurations against CIS Benchmarks                     | [Website](https://www.cisecurity.org/cis-cat)                        |

## 11. Windows, Linux and Active Directory

Tools for host configuration review, identity security assessment and
authorized enterprise infrastructure testing.

| Tool Name                    | Description                                                               | Official Link                                              |
|------------------------------|---------------------------------------------------------------------------|------------------------------------------------------------|
| BloodHound Community Edition | Visualize Active Directory relationships and permissions                  | [GitHub](https://github.com/SpecterOps/BloodHound)         |
| PingCastle                   | Active Directory security health assessment                               | [Website](https://www.pingcastle.com/)                     |
| Microsoft Sysinternals       | Windows troubleshooting, process and system inspection utilities          | [Website](https://learn.microsoft.com/en-us/sysinternals/) |
| Impacket                     | Python framework for network protocols and Windows environment assessment | [GitHub](https://github.com/fortra/impacket)               |
| Seatbelt                     | Windows security posture and configuration auditing                       | [GitHub](https://github.com/GhostPack/Seatbelt)            |
| PEASS-ng                     | Local system security configuration auditing scripts                      | [GitHub](https://github.com/peass-ng/PEASS-ng)             |
| John the Ripper              | Password hash security auditing                                           | [Website](https://www.openwall.com/john/)                  |
| Hashcat                      | Password hash security auditing                                           | [Website](https://hashcat.net/hashcat/)                    |
| THC Hydra                    | Authorized authentication security assessment tool                        | [GitHub](https://github.com/vanhauser-thc/thc-hydra)       |

## 12. Cloud, Containers and DevSecOps

Tools for cloud posture assessment, infrastructure-as-code review,
container security and software supply-chain analysis.

| Tool Name              | Description                                                           | Official Link                                                 |
|------------------------|-----------------------------------------------------------------------|---------------------------------------------------------------|
| Prowler                | Cloud security posture assessment for supported cloud providers       | [GitHub](https://github.com/prowler-cloud/prowler)            |
| ScoutSuite             | Multi-cloud security auditing                                         | [GitHub](https://github.com/nccgroup/ScoutSuite)              |
| Checkov                | Infrastructure-as-code security scanning                              | [GitHub](https://github.com/bridgecrewio/checkov)             |
| Trivy                  | Scan containers, dependencies, filesystems and infrastructure as code | [GitHub](https://github.com/aquasecurity/trivy)               |
| Grype                  | Container and filesystem vulnerability scanning                       | [GitHub](https://github.com/anchore/grype)                    |
| Syft                   | Generate software bills of materials (SBOMs)                          | [GitHub](https://github.com/anchore/syft)                     |
| Gitleaks               | Detect exposed secrets in source code and repositories                | [GitHub](https://github.com/gitleaks/gitleaks)                |
| Semgrep                | Static code analysis using security rules                             | [Website](https://semgrep.dev/)                               |
| CodeQL                 | Semantic code analysis and vulnerability discovery                    | [Website](https://codeql.github.com/)                         |
| SonarQube              | Code quality and security analysis                                    | [Website](https://www.sonarsource.com/products/sonarqube/)    |
| OWASP Dependency-Check | Identify vulnerable third-party dependencies                          | [GitHub](https://github.com/dependency-check/DependencyCheck) |
| kube-bench             | Kubernetes configuration assessment against CIS Benchmarks            | [GitHub](https://github.com/aquasecurity/kube-bench)          |

## 13. Browser Extensions and Burp Extensions

Extensions can speed up technology identification, request inspection
and testing workflows. Review publisher identity and requested
permissions before installing any extension.

| Tool Name     | Description                                            | Official Link                                        |
|---------------|--------------------------------------------------------|------------------------------------------------------|
| Wappalyzer    | Browser extension for identifying website technologies | [Website](https://www.wappalyzer.com/)               |
| FoxyProxy     | Manage proxy configurations and switch proxies         | [Website](https://getfoxyproxy.org/)                 |
| Cookie-Editor | Inspect and manage browser cookies                     | [Website](https://cookie-editor.com/)                |
| ModHeader     | Modify HTTP request and response headers               | [Website](https://modheader.com/)                    |
| Requestly     | Intercept and modify HTTP requests                     | [Website](https://requestly.com/)                    |
| Retire.js     | Detect potentially vulnerable JavaScript libraries     | [Website](https://retirejs.github.io/retire.js/)     |
| JWT Editor    | Inspect and edit JWTs through Burp Suite               | [Burp BApp Store](https://portswigger.net/bappstore) |
| InQL          | GraphQL testing extension for Burp Suite               | [GitHub](https://github.com/doyensec/inql)           |
| Hack-Tools    | Browser-based collection of security testing utilities | [GitHub](https://github.com/LasCC/Hack-Tools)        |

*Note: Some entries are standalone utilities or Burp Suite extensions
rather than browser extensions. Availability may differ between Chrome
and Firefox.*

## 14. Wireless Security and Network Monitoring

Tools for wireless environment assessment, packet monitoring and network
intrusion detection. Test only networks where you have authorization.

| Tool Name   | Description                                                     | Official Link                              |
|-------------|-----------------------------------------------------------------|--------------------------------------------|
| Kismet      | Wireless network discovery and monitoring                       | [Website](https://www.kismetwireless.net/) |
| Aircrack-ng | Wireless network security auditing suite                        | [Website](https://www.aircrack-ng.org/)    |
| Suricata    | Network intrusion detection, prevention and security monitoring | [Website](https://suricata.io/)            |
| Snort       | Network intrusion detection and prevention system               | [Website](https://www.snort.org/)          |
| Arkime      | Large-scale network traffic capture and search                  | [Website](https://arkime.com/)             |

## 15. Reporting and Vulnerability Management

Tools for recording evidence, organizing findings, tracking remediation
and communicating assessment results.

| Tool Name             | Description                                                     | Official Link                                             |
|-----------------------|-----------------------------------------------------------------|-----------------------------------------------------------|
| Dradis                | Centralized penetration testing documentation and collaboration | [Website](https://dradis.com/)                            |
| Faraday               | Collaborative vulnerability management platform                 | [GitHub](https://github.com/infobyte/faraday)             |
| DefectDojo            | Vulnerability management and security findings tracking         | [GitHub](https://github.com/DefectDojo/django-DefectDojo) |
| FIRST CVSS Calculator | Calculate vulnerability severity scores                         | [Website](https://www.first.org/cvss/calculator/4.0)      |
| Markdown Guide        | Reference for writing Markdown documentation                    | [Website](https://www.markdownguide.org/)                 |

## 16. Useful Reference Websites

Directories and authoritative resources for finding more tools and
security guidance.

| Resource         | Description                                        | Official Link                                        |
|------------------|----------------------------------------------------|------------------------------------------------------|
| ProjectDiscovery | Reconnaissance and security testing tool ecosystem | [Website](https://projectdiscovery.io/)              |
| SecTools.org     | Network security tool directory                    | [Website](https://sectools.org/)                     |
| Awesome Security | Curated list of cybersecurity resources            | [GitHub](https://github.com/sbilly/awesome-security) |
| Kali Linux Tools | Tools packaged and documented for Kali Linux       | [Website](https://www.kali.org/tools/)               |
| CERT-In          | Indian cybersecurity advisories and resources      | [Website](https://www.cert-in.org.in/)               |

------------------------------------------------------------------------

## Notes

- Tool features, licensing, availability and supported platforms can
  change. Check the official project page before installation or use.
- Some tools have free and paid editions. Review the vendor’s current
  licensing terms.
- A scanner result is not automatically a confirmed vulnerability.
  Validate findings and identify false positives.
- Record tool versions, target scope, timestamps, evidence and
  remediation recommendations.
- Keep testing within the approved scope, test window and rules of
  engagement.

## Contributing

Suggestions for additional tools, corrections and improved official
links are welcome. When suggesting a tool, include:

1.  Tool name
2.  Short description
3.  Relevant category
4.  Official website or source-code repository

Please prefer official project links over third-party download sites.
