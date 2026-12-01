# Weekly IT Security Update — Week Ending 2026-12-02

Coverage: 2026-11-25 to 2026-12-02. Compiled from public news and vendor/agency sources via web search; figures are as first reported and may change. Many items come from aggregators and trackers rather than primary sources, and sources disagree on some dates and CVE IDs. Verify against CISA KEV and vendor advisories before acting. A reported Global Affairs Canada breach could not be corroborated and is left out.

## 1. Major security incidents

| Incident | Highlights |
|---|---|
| Optimizely Web supply-chain attack ("OptimJack") | Around Nov 16, malicious JavaScript was served from Optimizely's CDN to 178 organizations' websites (reports name Zoom, BBC, CNN, GitLab, IKEA, HSBC, Equifax). It acted as a malware/stealer delivery channel. Optimizely has not publicly disclosed the initial access vector; reports vary (one cites write access to customer Project JavaScript fields). |
| SAP developer ecosystem ("Mini Shai-Hulud") | A TeamPCP-attributed npm campaign poisoned SAP CAP and Cloud MTA build packages and stole GitHub, cloud and AI-tool secrets. A tracker also reports suspicious GitHub activity on SAP code using stolen employee tokens. The timeline is unclear: some sources date the npm incident to May 2026. |
| VMware vCenter zero-day (continuing) | A China-nexus group reportedly exploited it from early September. Patched Nov 19 (VMSA-2026-0009), no workaround. Treat as possible prior compromise. |
| Check Point management servers | GreyNoise (Nov 23) reported a crew (GT13) using the SmartConsole login bypass CVE-2026-16232. |
| Breach trackers (unverified) | Barclays (SSNs reportedly exposed), McKesson (health and financial data), College Board (confirmed). One tracker counted 87 new breaches in 24 hours against a ~57/day baseline. |

## 2. Major tool and platform security updates

- **CISA KEV:** 44 entries were added in November, reportedly the most of any month in 2026.
  - Late additions: Cisco Expressway (CVE-2026-76466, CVSS 9.8, unauthenticated root RCE on clustered devices), SAP NetWeaver, Apache Roller, two GeoServer flaws (Nov 25), N-able MailAssure, MONAI Label (fixed in 0.8.6).
  - Mitel MiCollab was reportedly exploited before a patch existed.
- **Chrome / Android (Nov 9–12):** Chrome patched an exploited zero-day in its XML component (CVE-2026-125350), and CISA added it to KEV on Nov 10. An emergency update on Nov 11 reportedly fixed 83 flaws, five critical. Brave and Edge followed with Chromium 157 builds.
- **Android November bulletin:** reportedly patches over 200 vulnerabilities.
- **Broadcom VMSA-2026-0011 (Nov 24):** further vCenter, ESX and Tools flaws, including critical ESX RCE.

## 3. Reports and advisories (international, national, large networks)

- **UK NCSC Annual Review 2026 (early Nov):** 1,831 reported attacks and 337 incidents needing its Incident Management Team. It warns AI-powered malware is highly likely to feature in a ransomware attack on UK critical infrastructure by 2028.
- **Vulnerability trend (Nov 2026 roundup using ENISA EUVD data):** record KEV volume; exploitation is moving faster than patch cycles.
- **Recurring theme:** AI-assisted attackers (autonomous exploitation of MONAI Label, ARTEX framework from last week's FBI FLASH) shorten the time from disclosure to compromise.
- **Supply chain:** Optimizely and SAP/npm show third-party scripts and developer pipelines are first-party risk.
- No ransomware-specific CISA or ENISA advisory was found for this week.

## 4. Recommendations from agencies and professionals

1. Treat KEV entries as emergency changes (federal deadlines are typically 3 weeks or less, often days): Cisco Expressway, vCenter/ESX, SAP, Chrome, Check Point.
2. For vCenter and Check Point management planes, assume possible compromise: review logs, rotate credentials, restrict management exposure.
3. Third-party web scripts: use Subresource Integrity or CSP, inventory and minimize tag-manager/A-B-testing scripts, and monitor CDN-served code changes.
4. Developer pipelines: pin and verify npm dependencies, rotate CI/GitHub tokens, scope tokens narrowly, and audit GitHub Actions workflow changes.
5. Plan for AI-speed adversaries (NCSC, FBI): shorten patch windows and automate detection and response.

## Sources

- [Tuskira — Advisory Report, November 2026](https://www.tuskira.ai/blog/advisory-report-november-2026)
- [QUE.com — CISA emergency KEV additions / vCenter zero-day](https://que.com/four-critical-flaws-in-one-day-cisas-emergency-kev-additions-expose-a-vcenter-zero-day-exploited-since-september/)
- [shattered.io — Cisco Expressway KEV](https://shattered.io/cisco-expressway-cve-2026-76466-cvss-9-8-root-rce-kev-nov-29/)
- [sec-news.ai — CISA KEV update](https://www.sec-news.ai/news/cisa-updates-kev-catalog-with-10-exploited-vulnerabilities)
- [Vulnerability Report — November 2026](http://www.vulnerability-lookup.org/2026/12/01/vulnerability-report-november-2026/)
- [Industrial Cyber — NCSC Annual Review 2026](https://industrialcyber.co/critical-infrastructure/ncsc-annual-review-2026-warns-ai-powered-malware-could-target-uk-critical-infrastructure-by-2028/)
- [Socket — Optimizely supply chain attack](https://socket.dev/blog/optimizely-supply-chain-attack)
- [Dark Reading — TeamPCP / SAP Mini Shai-Hulud](https://www.darkreading.com/cloud-security/teampcp-sap-packages-mini-shai-hulud)
- [eSecurityPlanet — Chrome zero-day patch](https://www.esecurityplanet.com/news/news-google-chrome-zero-day-patch/)
- [SecurityWeek — Android November 2026 updates](https://www.securityweek.com/androids-november-2026-updates-patch-over-200-vulnerabilities/amp/)
- [Recent Breaches tracker](https://recentbreaches.com/)
