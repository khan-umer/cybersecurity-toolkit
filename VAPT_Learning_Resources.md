# VAPT & Cybersecurity Testing – Useful Resources

A structured offline reference of vulnerable web applications, practice
platforms, security testing tools, frameworks, standards and
vulnerability databases.

**Purpose:** Hands-on practice and reference for Web Application VAPT
and Cybersecurity Testing.

> **Safety:** Practise only on applications you own, local lab
> instances, or platforms that explicitly authorize testing. Public demo
> sites are shared environments; follow their published rules and avoid
> disruptive or unrestricted testing.

------------------------------------------------------------------------

## 1. Vulnerable Web Applications

### 1.1 Open-source vulnerable web applications

| Tool / Resource                        | Description                                                                                                                                                            | Official Link                                                                                             |
|:---------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------|
| OWASP Juice Shop                       | Modern intentionally vulnerable web application covering injection, XSS, authentication, access control, business logic and other OWASP-related issues.                | [Website](https://owasp.org/www-project-juice-shop/) · [GitHub](https://github.com/juice-shop/juice-shop) |
| DVWA – Damn Vulnerable Web Application | PHP/MySQL-based vulnerable application for practising SQL Injection, XSS, CSRF, file inclusion, file upload and command injection across configurable security levels. | [GitHub](https://github.com/digininja/DVWA)                                                               |
| OWASP WebGoat                          | Interactive, lesson-based application for learning web vulnerabilities such as injection, authentication, access control and XXE.                                      | [Website](https://owasp.org/www-project-webgoat/) · [GitHub](https://github.com/WebGoat/WebGoat)          |
| OWASP Mutillidae II                    | Deliberately vulnerable PHP application with a broad range of web security exercises for manual testing.                                                               | [GitHub](https://github.com/webpwnized/mutillidae)                                                        |
| OWASP Security Shepherd                | Gamified web and mobile security training platform with interactive vulnerability challenges.                                                                          | [GitHub](https://github.com/OWASP/SecurityShepherd)                                                       |
| bWAPP – Buggy Web Application          | Vulnerable web application containing many vulnerability categories, including SQLi, XSS, CSRF, XXE and SSRF.                                                          | [GitHub](https://github.com/raesene/bWAPP)                                                                |
| OWASP crAPI                            | Intentionally vulnerable API application for practising API authentication, authorization, BOLA and business logic testing.                                            | [GitHub](https://github.com/OWASP/crAPI)                                                                  |
| VAmPI – Vulnerable API                 | Python Flask-based vulnerable REST API designed for API security testing and OWASP API Security risks.                                                                 | [GitHub](https://github.com/erev0s/VAmPI)                                                                 |

### 1.2 Specialized and additional vulnerable projects

| Tool / Resource                           | Description                                                                                                            | Official Link                                    |
|:------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------|
| Google Gruyere                            | Web security training application with exercises involving XSS, cross-site request forgery and information disclosure. | [Website](https://google-gruyere.appspot.com/)   |
| Google Firing Range                       | Browser-side security testing application, particularly useful for XSS test cases.                                     | [GitHub](https://github.com/google/firing-range) |
| Hackazon                                  | Vulnerable e-commerce application for practising web application security testing.                                     | [GitHub](https://github.com/rapid7/hackazon)     |
| Conviso Vulnerable Web Application (CVWA) | Vulnerable web application project useful for security scanner testing and practice.                                   | [GitHub](https://github.com/convisolabs/CVWA)    |
| OWASP .NET Goat / NetGoat                 | Vulnerable .NET application for learning application security weaknesses in a .NET environment.                        | [GitHub](https://github.com/OWASP/NetGoat)       |
| gRPC Goat                                 | Deliberately vulnerable environment for learning and practising gRPC security testing.                                 | [GitHub](https://github.com/rootxjs/grpc-goat)   |

------------------------------------------------------------------------

## 2. Online Web Application Security Practice Platforms

| Tool / Resource                  | Description                                                                                                                                         | Official Link                                   |
|:---------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------|
| PortSwigger Web Security Academy | Free interactive web security labs covering SQLi, XSS, CSRF, SSRF, XXE, access control, authentication and more. Excellent for Burp Suite practice. | [Website](https://portswigger.net/web-security) |
| TryHackMe                        | Guided cybersecurity learning rooms and paths, including beginner-friendly web application security exercises.                                      | [Website](https://tryhackme.com/)               |
| Hack The Box Academy             | Structured learning modules and practical exercises for web penetration testing and broader security topics.                                        | [Website](https://academy.hackthebox.com/)      |
| PentesterLab                     | Practical web security exercises covering common and advanced web application vulnerabilities.                                                      | [Website](https://pentesterlab.com/)            |
| Root-Me                          | Large collection of cybersecurity challenges, including web client and web server exercises.                                                        | [Website](https://www.root-me.org/)             |

*Note: These are training platforms, not necessarily open-source
applications. Some content may require an account or paid subscription.*

------------------------------------------------------------------------

## 3. Public Vulnerable Demo Websites

| Tool / Resource       | Description                                           | Official Link                                  |
|:----------------------|:------------------------------------------------------|:-----------------------------------------------|
| Acunetix Acuart       | Public intentionally vulnerable PHP demo application. | [Website](http://testphp.vulnweb.com/)         |
| Acunetix Test ASP.NET | Public vulnerable ASP.NET demo target.                | [Website](http://testaspnet.vulnweb.com/)      |
| Acunetix Test HTML5   | Public HTML5/web application demo target.             | [Website](http://testhtml5.vulnweb.com/)       |
| Google Gruyere        | Browser-accessible web security training application. | [Website](https://google-gruyere.appspot.com/) |
| OWASP Juice Shop Demo | Public demonstration instance of OWASP Juice Shop.    | [Website](https://demo.owasp-juice.shop/)      |

**Important:** Public demo sites are shared environments. Follow the
owner’s published authorization and scope. Do not perform destructive
testing, denial-of-service testing, high-volume fuzzing, broad automated
scanning or tests involving other users’ data. Use a local deployment
for unrestricted practice.

------------------------------------------------------------------------

## 4. VAPT Methodologies, Testing Guides & Security Standards

| Tool / Resource    | Description                                                                                                                        | Official Link                                                                        |
|:-------------------|:-----------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------|
| OWASP WSTG         | Web Security Testing Guide: web application security testing methodology, test cases and guidance.                                 | [Website](https://owasp.org/www-project-web-security-testing-guide/)                 |
| OWASP ASVS         | Application Security Verification Standard: security requirements for designing, developing and verifying web applications.        | [Website](https://owasp.org/www-project-application-security-verification-standard/) |
| OWASP API Security | API Security Top 10 and related guidance for identifying and understanding common API security risks.                              | [Website](https://owasp.org/www-project-api-security/)                               |
| OWASP MASVS        | Mobile Application Security Verification Standard for mobile application security requirements and assessment.                     | [Website](https://mas.owasp.org/MASVS/)                                              |
| OWASP MASTG        | Mobile Application Security Testing Guide with mobile testing techniques and test cases.                                           | [Website](https://mas.owasp.org/MASTG/)                                              |
| PTES               | Penetration Testing Execution Standard: framework describing phases and activities of a penetration test.                          | [Website](http://www.pentest-standard.org/)                                          |
| NIST SP 800-115    | Technical Guide to Information Security Testing and Assessment.                                                                    | [Website](https://csrc.nist.gov/pubs/sp/800/115/final)                               |
| MITRE ATT&CK       | Knowledge base of adversary tactics, techniques and procedures, useful for understanding attacker behavior and mapping detections. | [Website](https://attack.mitre.org/)                                                 |

------------------------------------------------------------------------

## 5. Vulnerability Databases & Security References

| Tool / Resource           | Description                                                                                                              | Official Link                                          |
|:--------------------------|:-------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------|
| CVE                       | Common Vulnerabilities and Exposures: public identifiers for known cybersecurity vulnerabilities.                        | [Website](https://www.cve.org/)                        |
| NVD                       | National Vulnerability Database with vulnerability references, severity metrics and CVSS information.                    | [Website](https://nvd.nist.gov/)                       |
| CVSS                      | Common Vulnerability Scoring System: framework for communicating vulnerability severity.                                 | [Website](https://www.first.org/cvss/)                 |
| CWE                       | Common Weakness Enumeration: catalogue of software and hardware weakness types.                                          | [Website](https://cwe.mitre.org/)                      |
| Exploit Database          | Public archive of exploits and vulnerable software references for security research. Use responsibly in authorized labs. | [Website](https://www.exploit-db.com/)                 |
| OWASP Top 10              | Awareness document describing important web application security risk categories.                                        | [Website](https://owasp.org/www-project-top-ten/)      |
| OWASP API Security Top 10 | Awareness document describing major API security risk categories.                                                        | [Website](https://owasp.org/www-project-api-security/) |

------------------------------------------------------------------------

## 6. Security Testing Tools

| Tool / Resource | Description                                                                                                               | Official Link                                          |
|:----------------|:--------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------|
| Burp Suite      | Intercepting proxy and web application security testing toolkit for inspecting and modifying HTTP requests and responses. | [Website](https://portswigger.net/burp)                |
| OWASP ZAP       | Open-source web application security scanner and intercepting proxy.                                                      | [Website](https://www.zaproxy.org/)                    |
| Nmap            | Network discovery and service/version detection tool for authorized lab environments.                                     | [Website](https://nmap.org/)                           |
| ffuf            | Fast web fuzzer useful for authorized content and directory discovery.                                                    | [GitHub](https://github.com/ffuf/ffuf)                 |
| Nikto           | Web server scanner for checking common server issues and potentially risky configurations.                                | [GitHub](https://github.com/sullo/nikto)               |
| Postman         | API development and testing platform for creating and sending HTTP requests.                                              | [Website](https://www.postman.com/)                    |
| Chrome DevTools | Browser developer tools for inspecting frontend behavior, storage, network requests and responses.                        | [Website](https://developer.chrome.com/docs/devtools/) |

------------------------------------------------------------------------

## 7. VAPT Topic-to-Lab Mapping

| VAPT / Security Topic              | Recommended Application / Lab                                     |
|:-----------------------------------|:------------------------------------------------------------------|
| SQL Injection (SQLi)               | DVWA, WebGoat, Juice Shop, Mutillidae                             |
| Cross-Site Scripting (XSS)         | Juice Shop, DVWA, Google Gruyere, WebGoat                         |
| Cross-Site Request Forgery (CSRF)  | DVWA, WebGoat, Mutillidae                                         |
| IDOR / Broken Access Control       | Juice Shop, crAPI, WebGoat                                        |
| Authentication vulnerabilities     | DVWA, Juice Shop, WebGoat                                         |
| Session management                 | WebGoat, Juice Shop                                               |
| File upload vulnerabilities        | DVWA, Mutillidae                                                  |
| Directory traversal / LFI          | DVWA, bWAPP                                                       |
| Server-Side Request Forgery (SSRF) | bWAPP and dedicated SSRF training labs                            |
| XML External Entity (XXE)          | WebGoat, bWAPP                                                    |
| Command injection                  | DVWA, bWAPP                                                       |
| API security                       | OWASP crAPI, VAmPI                                                |
| GraphQL security                   | Juice Shop and dedicated GraphQL labs                             |
| Business logic vulnerabilities     | Juice Shop, crAPI                                                 |
| Security misconfiguration          | Juice Shop, DVWA, Mutillidae                                      |
| Web scanner validation             | Juice Shop and intentionally vulnerable scanner-test applications |

*This mapping is a starting point. Check each lab’s actual challenges
and documentation; not every application covers every vulnerability
variant.*

------------------------------------------------------------------------

## 8. Useful Directories & Collections

| Tool / Resource                                    | Description                                                                                     | Official Link                                                 |
|:---------------------------------------------------|:------------------------------------------------------------------------------------------------|:--------------------------------------------------------------|
| OWASP Vulnerable Web Applications Directory (VWAD) | Directory for discovering intentionally vulnerable applications and security training projects. | [Website](https://vwad.owasp.org/)                            |
| Awesome Vulnerable Apps                            | Community-maintained collection of vulnerable applications for security practice.               | [GitHub](https://github.com/vavkamil/awesome-vulnerable-apps) |
| Awesome Vulnerable Web Applications                | Additional community collection of vulnerable web application resources.                        | [GitHub](https://github.com/geeksonsecurity/vuln-web-apps)    |

------------------------------------------------------------------------

## 9. Suggested Learning Sequence

| Step | Application / Resource           | Learning Objective                                                                         |
|:-----|:---------------------------------|:-------------------------------------------------------------------------------------------|
| 1    | DVWA                             | Learn common vulnerabilities and observe how behavior changes across security levels.      |
| 2    | OWASP Juice Shop                 | Practise testing a modern web application and explore varied workflows and business logic. |
| 3    | OWASP WebGoat                    | Follow guided lessons to understand vulnerability root causes and defensive fixes.         |
| 4    | Mutillidae II or bWAPP           | Broaden manual testing experience across additional vulnerability categories.              |
| 5    | OWASP crAPI or VAmPI             | Start API security testing, including authentication and authorization concepts.           |
| 6    | PortSwigger Web Security Academy | Deepen topic knowledge with structured labs and Burp Suite practice.                       |

### Suggested notes to record for every exercise

- Objective and prerequisites
- Application and lab scenario
- Request/response observations
- Vulnerability explanation and impact
- Evidence collected
- Remediation recommendation
- Retest result

------------------------------------------------------------------------

## 10. Lab Setup & Safety Checklist

- [ ] Prefer local Docker deployments or isolated virtual machines for
  vulnerable applications.
- [ ] Keep vulnerable services bound to localhost or an isolated lab
  network unless remote access is deliberately configured and secured.
- [ ] Do not expose vulnerable applications directly to the public
  internet.
- [ ] Use test accounts and synthetic data; never use real personal or
  business data.
- [ ] Take VM snapshots before changing configurations or running
  experiments.
- [ ] Check project documentation for supported Docker, operating system
  and CPU architecture.
- [ ] On Apple Silicon Macs (M-series), check whether the image supports
  ARM64 or requires emulation.
- [ ] Keep vulnerable lab environments separate from personal browsing
  and important accounts.
- [ ] Test public training targets only within their stated
  authorization and scope.
- [ ] Record findings and remediation, not just proof-of-concept
  results.

------------------------------------------------------------------------

## Document Notes

This is an offline bookmark/reference list. Opening the links requires
an internet connection. Project availability, maintenance, installation
steps and terms may change; verify details in the official documentation
before deployment.
