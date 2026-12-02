# Weekly Tech Update Report — 2026-12-03

Window: 2026-11-26 → 2026-12-03 (searched on 2026-12-03).

> **Reliability note.** This report comes from web search snippets only. I did not open the official release pages. Many results had no dates, or dates just before the window, so I list those as "recent context". Please verify security-critical items (especially the Java and Node.js CVE details) against the vendor advisories before acting. Items marked "no data found" had no usable result. That does not mean there was no release.

## Highlights

1. **Java November CPU (released about Nov 17, just before the window).** Microsoft's notes say the release fixes CVE-2026-114938 ("Java4Shell"), memory corruption that can allow unauthenticated RCE under certain conditions. Check that your JDKs are patched.
2. **Node.js security release (Nov 11).** A third-party report lists v26.13.1, v24.22.3 and v22.23.5, covering 16 CVEs, 7 of them HIGH. It follows an Oct 21 Brotli RCE fix (CVE-2026-111497).
3. **PostgreSQL 14 is end-of-life.** The Nov 12 minor releases (18.7, 17.12, 16.16, 15.20, 14.25) were the last for 14 and fixed 52 security issues. PostgreSQL 19 went GA on Nov 19.
4. **Gradle 9.9.x.** Patch releases fix security vulnerabilities (9.9.1 on Nov 10, 9.9.2 on Nov 19, 8.14.7 on Nov 11).
5. **Docker Engine (Nov 16).** Security fix for unbounded reads when parsing user, group and ID-mapping files. **Breaking change:** loopback addresses are no longer treated as insecure registries automatically.

## Java

| Tool | Latest seen | Date | Notes |
|---|---|---|---|
| JDK core | Oracle 11.0.33.1; Temurin 17.0.21, 21.0.13, 25.0.5, 27.0.1 | ~2026-11-17 | November CPU. Fixes CVE-2026-114938 (RCE). Ubuntu USN-9154-1 and AlmaLinux ALSA-2026:100567 (Critical) followed. JDK 28 appears in InfoQ roundups. |
| Netty | 4.2.18.Final, 4.1.138.Final | 2026-09-09 | No November release found. Many CVE fixes in the codec, handler and OCSP modules. 4.1 reaches EOL on 2027-07-01. |
| Vert.x | 4.5.27 (fixes CVE-2026-6860), 5.0.12 | undated; 5.0.12 on 2026-05-05 | Vert.x 4 gets bug fixes until April 2027. |
| Spring | Boot 4.2.0-RC1 (Oct); Boot 4.2 and Framework 7.1 scheduled for 2026-11-19 | n/a | **Not confirmed GA.** Framework 7.1 is expected to deprecate `RestTemplate` in favor of `RestClient`. Boot 4.1 gets security updates until 2027-07-31. |
| Hibernate | ORM 8.0.0 RC1 and Reactive RC1 (Nov 9 roundup); Reactive 4.5 is stable (Vert.x 5.1, ORM 7.4) | Nov 2026 | ORM 8 is a major version, so expect breaking changes. |
| JDBC | no data found | | |
| Protobuf | no data found | | |
| Dagger | no data found | | |
| Jackson | 2.22.0 (seen in a dependency report) | undated | Jackson 3.x is in the pre-release line (3.0-rc5 in that report). |
| Log4j | 2.25.2 stable; 3.0.0-beta2/3 | undated | 3.x is still beta. |
| Guava | 33.6.0-jre (listed as newest) | undated | |
| JUnit | 6.1.1 (listed as latest) | undated | A Dependabot PR moved the JUnit BOM from 5.13.4 to 6.0.3. |
| Maven | no data found | | |
| Gradle | 9.9.0 (Nov 6), 9.9.1 (Nov 10), 9.9.2 (Nov 19), 8.14.7 (Nov 11) | Nov 2026 | 9.9.0 adds Kotlin DSL incremental compilation and new JUnit Platform test filters. Patch releases fix security vulnerabilities (3 in 9.9.1 and 8.14.7, 4 in 9.9.2). |

## Node.js

| Tool | Latest seen | Notes |
|---|---|---|
| Node core | v26.13.1, v24.22.3, v22.23.5 (2026-11-11) | 16 CVEs, 7 HIGH, per a third-party report. Verify against the official advisory at nodejs.org/en/blog/vulnerability/november-2026-security-releases. EOL lines get no fixes. |
| axios | Advisories fixed in 0.32.0 and 1.16.0 (maxBodyLength); CVE-2026-42037 (CRLF injection in the multipart Content-Type header, Red Hat record dated 2026-11-05); CVE-2026-44492 (SSRF, High) | Upgrade to the latest 1.x. |
| bcryptjs | no data found | |
| express | no advisory found | |
| moment | no data found | |
| pg | no data found | |
| sequelize | CVE-2026-30951 (SQL injection in the JSON/JSONB where-clause cast type) | Fixed in 6.37.8 or later. |
| socket.io | CVE-2026-69185 (memory exhaustion) | Fixed in 4.2.7 (4.x), 3.4.5 (2.x) and 3.3.6 (client 2.x). No workaround. |
| jest | The Jest preset moved to `@react-native/jest-preset` (React Native 0.85+) | No Jest release found. |
| prettier | no data found | |
| ReactJS | no release found | React is now under the independent React Foundation (Linux Foundation). |
| React Native | 0.88 (Oct 19, no breaking changes); 0.89 RC1 (Nov 9); 0.89 stable scheduled 2026-12-07 | 0.88 adds web-based event dispatching, variable fonts and SceneDelegate. |

## Database and Storage

| Tool | Latest seen | Notes |
|---|---|---|
| Oracle | no data found | The Oracle Java CPU is listed above. |
| PostgreSQL | 18.7, 17.12, 16.16, 15.20, 14.25 (2026-11-12); 19 GA (2026-11-19) | 52 security fixes. 14 is EOL. tzdata 2026f (Canada: Northwest Territories and Manitoba move to year-round offsets). |
| Redis | Open Source 8.12 RC1 (Oct); Redis Software 8.2.6-25 (Oct) | No November GA found. Redis Iris (AI-agent context tooling) announced Nov 5. |
| Kafka | 4.4.0 (2026-10-22) | The next version is 4.5.0, with KIP freeze on 2027-01-13. |
| MongoDB | 9.0 major release (listed under Sept updates) | Atlas updates in Nov (Nov 12 and Nov 18). |
| Cassandra | no data found | |
| Elasticsearch | 9.5.6 (updated 2026-11-03, via an aggregator) | Includes a Lucene 10.5.1 upgrade. |
| BigQuery | no Nov 2026 entry found | |

## OS and Platform

| Tool | Latest seen | Notes |
|---|---|---|
| Docker | Engine 29.x; release on 2026-11-16 | Security fix (see Highlights). **Breaking:** loopback is no longer auto-insecure for registries. 29.9.1 (Oct 14) was also a security update. |
| Kubernetes | 1.35.x (1.35.9 on 2026-09-15 in a cached page); 1.36.x | A December patch slot exists, with no date confirmed. 1.35 enters maintenance mode on 2026-12-28 and reaches EOL on 2027-02-28. 1.34 is EOL (2026-10-27). |
| GCE / GKE / Cloud Storage | Undated entries only | GKE in-place node upgrades for Standard CPU node pools; Compute Engine snapshot recycle-bin retention (preview). |
| Google Cloud, other | Nov 16: App Hub multi-regional; Nov 19: Dataproc image 4.0 GA | |
| GC Map / Translate API, Google Analytics | no data found | |
| AWS (S3, EC2, Lambda, EKS, CloudFront, Route 53) | no re:Invent 2026 coverage found | Earlier 2026 items: S3 Files (Lambda can mount S3 as a file system) and CloudFront origin mTLS. |
| Cloudflare | Billing changes only (Apple Pay, Google Pay and PayPal at checkout; budget alerts on by default) | Undated. |
| Firebase, PayPal | no data found | |
| Apple Pay | Third-party SDK updates only | |

## Suggested actions

- Patch the JDKs to the November CPU builds (CVE-2026-114938).
- Move Node.js to the Nov 11 security releases.
- Plan a migration off PostgreSQL 14.
- Upgrade sequelize (6.37.8 or later), socket.io (4.2.7 or later) and axios.
- Check your Docker insecure-registry configuration after the Nov 16 change.
- Run `npm audit` and an OWASP dependency check for the libraries marked "no data found".
