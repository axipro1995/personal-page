# Weekly IT Security Update — Week Ending 2026/12/09

Coverage: 2026/12/02 – 2026/12/09. Compiled from public news and tracker sites. Many are secondary sources, so record counts are provisional and unverified unless noted. Check primary disclosures before acting on any figure.

## 1. Major security incidents

| Organization | Incident | Notes |
|---|---|---|
| **Woolworths (Australia)** | Customer database breach (~14M records held). Online shopping and rewards program shut down after a "further cyber incident". | Actors advertise ~10.3M records; the company says the sample is unverified. [ABC News](https://abc.net.au/news/2026-12-08/woolworths-shuts-down-website-over-cyber-incident/107475488) |
| **DoorDash** | Breach dataset added to Have I Been Pwned (~273.9M unique emails). | DoorDash says passwords and card data were not accessed. A 6.9M-record sample was published. |
| **HashiCorp** | Two bot accounts abused to steal secrets, including Vault and Terraform release-signing credentials. | Aikido found no malicious release published. Releases are now restricted. Supply-chain risk. |
| **Nestlé** | Two groups claim theft of 987K+ employee and partner records. | Under investigation. |
| **NRG / Direct Energy** | Customer data theft disclosed. LockBit had claimed Direct Energy days earlier. | Ransomware. |
| **Osaic Wealth** | Breach affecting ~3.34M people. | Financial sector. |
| **LG Energy Solution** | Systems taken offline after an external cyberattack. | Manufacturing. |
| **KARTE (Japan)** | Reported exposure of data from ~570 companies. | Third-party/SaaS exposure. |

Sources: [Weekly Threat Roundup (Dec 7)](https://www.thehackerwire.com/weekly-threat-roundup-dec-7-2026-artex-woolworths-osaic-foxconn-transnet/), [Hackmageddon December 2026 timeline](https://www.hackmageddon.com/2026/12/02/december-2026-cyber-attacks-timeline/), [Top data breaches of December 2026](https://sharkstriker.com/blog/data-breaches-in-december-2026/).

**Takeaways:** Retail and consumer platforms are being hit with data theft plus service disruption. Compromised bot and service accounts in the developer toolchain (HashiCorp) are a repeat supply-chain pattern.

## 2. Major tool and platform security updates

- **Actively exploited flaws (CISA KEV):** Azure API Management, PingIDM and Mitel MiCollab. Late-November additions included 10 entries (Danfoss AK-SM 800A, several Mitel MiCollab bugs, Juniper, Vates Xen Orchestra), plus Drupal Core and GeoServer with a federal fix deadline of 2026/11/30. [CISA bulletin](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434222d), [Security Affairs](https://securityaffairs.com/?p=204185).
- **Microsoft Patch Tuesday (December 2026):** Released 2026/12/08–09. I could not find coverage yet, so check the [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide) and BleepingComputer. Earlier 2026 releases were record-sized (July: 570 flaws; September: 966 flaws).
- **Browsers and edge devices:** 2026 has seen repeated Chrome zero-days (V8/Dawn) and Fortinet, Cisco, Ivanti and Citrix flaws on the KEV list. I could not confirm December-specific releases, so apply vendor patches from the Chrome Releases blog, Fortinet PSIRT and Cisco advisories.
- **HashiCorp:** Review any Vault or Terraform artifacts pulled recently and rotate signing and CI secrets.

## 3. Reports: international, country, network, organization

- **International (NSA, 2026/12/02):** Urged National Security Systems operators to speed up migration to post-quantum cryptography. A SANS NewsBites item notes commentators reading the algorithm mentions as a possible sign of weakness in ECC P-256 (speculation). [SANS NewsBites](https://www.sans.org/newsletters/newsbites/xxviii-89).
- **International (CISA, 2026/12/01):** *Defending Against Malicious Use of Agentic Offensive Frameworks*, cross-referencing a Canadian Centre for Cyber Security advisory on AI-enabled attack automation. [CISA bulletin](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d).
- **Vietnam:** No new December report found. Reference points: the NCA survey counted ~552K attacks in 2025, with 52%+ of organizations harmed. Cisco *Relentless Defense 2026* says 95% of Vietnamese organizations had a security incident in the past 12 months, with 40%+ involving AI. The HPT HSOC H1 2026 report is also available. Decree 333/2026/NĐ-CP (2026/08/19) implements Cybersecurity Law 116/2025/QH15. [VietnamPlus](https://www.vietnamplus.vn/ai-dang-lam-gia-tang-muc-do-rui-ro-an-ninh-mang-tai-viet-nam-post1141914.vnp), [Nhân Dân](https://nhandan.vn/viet-nam-phai-doi-mat-voi-khoang-552000-cuoc-tan-cong-mang-trong-nam-2025-post936719.html), [HSOC H1 2026](https://hpt.vn/Uploads/File/HSOC-Threat-Monitoring-Research-Report-H1-2026.pdf).
- **Large networks (CIS/MS-ISAC):** 43 advisories in 2026 Q3, 12 on vulnerabilities exploited in the wild. [CIS](https://www.cisecurity.org/cybersecurity-threats).

No new ENISA, Mandiant or CrowdStrike publications were found for this week.

## 4. Recommendations from professionals and organizations

- **NSA:** Accelerate post-quantum cryptography migration. Inventory cryptographic dependencies and ask vendors about PQC roadmaps.
- **CISA / Canadian Cyber Centre:** Prepare for AI-driven offensive tooling with faster patching, tighter detection, and logging of automation-like behavior.
- **CISA KEV:** Treat KEV entries as the patch priority list and meet the stated deadlines. Prioritize internet-facing Mitel, Azure API Management, PingIDM, Drupal and GeoServer.
- **Supply chain (from HashiCorp):** Restrict and rotate bot and service-account credentials, protect release-signing keys, and verify artifact signatures.
- **Consumer breaches (DoorDash, Woolworths):** Expect phishing that uses leaked data. Use unique passwords and MFA, and watch for impersonation.

## Priority checklist for this week

1. Apply December Microsoft updates and check CISA KEV for items in your environment.
2. Patch edge and collaboration systems (Mitel, Fortinet, Cisco, Ivanti, Citrix, Chrome).
3. Rotate secrets that touch HashiCorp tooling and audit CI bot accounts.
4. Start or continue a cryptographic inventory for post-quantum readiness.
5. Remind staff and customers about phishing following the retail breaches.

*Limitations: the search tool returned partial December 2026 coverage, and some items above are unverified or could not be dated.*
