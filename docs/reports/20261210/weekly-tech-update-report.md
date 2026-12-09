# Weekly Technology Updates — 2026-12-10

Coverage: roughly 2026-12-03 to 2026-12-10, with recent context. Compiled with web search; many tools returned no dated results for the week. Those are marked **not confirmed** and should be checked on the official release page. Some figures come from third-party aggregators.

## Highlights (action items)

- **PostgreSQL**: Nov 12 security release fixes 52 CVEs (18.7, 17.12, 16.16, 15.20, 14.25). PG 14 is EOL. Patch soon, and rebuild C extensions.
- **Node.js**: a security release for all supported lines was announced for on or shortly after Dec 9. Details are not yet confirmed. The Nov 11 release fixed a high-severity HTTP/2 remote crash (22.x, 24.x, 26.x).
- **Spring Boot 4.0**: OSS support ends 2026-12-31. Plan the move to 4.1 or 4.2.
- **Redis**: 8.0 (STS) reached EOL on 2026-12-01. Open Source builds 8.10.4, 8.8.5 and 8.2.12 are listed around Dec 4.
- **Kubernetes**: v1.38 is planned for 2026-12-16 (third-party sources). It removes 20 feature gates.

## Java

| Tool | Latest found | Notes |
|---|---|---|
| JDK core | 25.0.4.1 (Aug 18, 2026); 8u501 (Jul 21) | JDK 25 is LTS. Oracle's October CPU (Oct 20) was the latest quarterly patch. No December release found. Next CPU is expected in January. |
| Netty | 4.2.17.Final (shipped with Vert.x 5.1.6) | Dec 2025 CVE-2025-67735 affected versions before 4.1.129 and 4.2.8. No Dec 2026 release found. |
| Vert.x | 5.1.6; 5.0.12 (CVE fixes); 4.5.27 | Vert.x 4 support runs to Apr 2027. |
| Spring | Boot 4.1.2 (Oct 23); 4.2.0-RC1 (Oct 23); 3.5.15 (Jun 10) | Sources conflict on whether 4.2 GA has shipped. Verify on spring.io. Boot 4.0 EOL is Dec 31, 2026. Boot 4.1 is supported to Jul 2027 and 4.2 to Dec 2027. |
| Hibernate | Reactive 4.5 (targets ORM 7.4, Vert.x 5.1); 5.0/5.1 betas against ORM 8.0.0.Beta4 | ORM 8 is in beta. Quarkus 4 moves to Jackson 3, Vert.x 5 and Hibernate ORM 8. |
| JDBC | Not confirmed | No data found. |
| Protobuf | Not confirmed | No data found. |
| Dagger | Not confirmed | No data found. |
| Jackson | 2.21.x seen; Jackson 3.0 GA exists | Not confirmed for this week. Jackson 3 is a breaking change (new package and API), which matters for Quarkus 4. |
| Log4j | Not confirmed | No data found. |
| Guava | Not confirmed | No data found. |
| JUnit | Jupiter 6.1.3 (aggregator, undated) | |
| Maven | Not confirmed | No data found. |
| Gradle | Not confirmed | No data found. |

## Node.js

| Tool | Latest found | Notes |
|---|---|---|
| Node core | Security release for all lines planned for ~Dec 9 (details pending). Nov 11 release covered 22.x, 24.x and 26.x. | Nov fix: HTTP/2 remote abort, CVE-2026-123863 (high). Dependency bumps: llhttp, undici, sqlite. |
| axios, bcryptjs, express, moment, pg, sequelize, socket.io, jest, prettier | Not confirmed | No dated results this week. |
| React | 19.2 (via Expo SDK 56) | No Dec release found. |
| React Native | 0.88.0 (reported Oct 15, 2026; aggregator) | Expo SDK 57 ships RN 0.86 (Jun 30). The two reports are hard to reconcile, so verify. |

## Database and Storage

| Tool | Latest found | Notes |
|---|---|---|
| Oracle | October 2026 CPU (Oct 20): 13 new Database patches, highest CVSS 8.8 | Next CPU is January 2027. |
| PostgreSQL | 18.7 / 17.12 / 16.16 / 15.20 / 14.25 (Nov 12); 19 RC2 | 52 CVEs, 140+ bugs. Headline: CVE-2026-6460 (type confusion leading to code execution). PG 14 is EOL, and one source says PG 15 is also at its last release (unconfirmed). Next release is Feb 11, 2027. |
| Redis | OSS 8.10.4, 8.8.5, 8.2.12 (~Dec 4) | Redis 8.0 STS reached EOL on Dec 1. |
| Kafka | 3.9.3 planned for December (not yet released) | Plan only. |
| MongoDB | Not confirmed | No release found. |
| Cassandra | Not confirmed | No data found. |
| Elasticsearch | Not confirmed | No dated entries found. |
| BigQuery | Not confirmed | No data found. |

## OS and Platform

| Tool | Latest found | Notes |
|---|---|---|
| Docker | Engine 25.0 maintenance end ~Dec 4 (moby table) | Non-binding. |
| Kubernetes | 1.37 current; 1.38 planned Dec 16 | 1.38 removes 20 feature gates and improves resource management and pod eviction. |
| GKE, GCE, GC Map/Translate/Storage, Google Analytics | Not confirmed | No data found. |
| AWS (S3, EC2, Lambda, EKS, CloudFront, Route 53) | re:Invent (Nov 30 to Dec 4) | Pre-event picks: Lambda 30-minute timeout, CloudFront Functions network calls (reduces the need for Lambda@Edge), Nitro Sandboxes for EKS/ECS/EC2, Route 53 record set protection. Post-keynote coverage not found. |
| Cloudflare, Firebase, PayPal, Apple Pay | Not confirmed | No data found. |

## Sources

- [Oracle JDK release notes](https://www.oracle.com/uk/java/technologies/javase/25-0-4-1-relnotes.html)
- [Spring Boot 4.0 EOL (HeroDevs)](https://www.herodevs.com/blog-posts/spring-boot-4-0-end-of-life)
- [Spring Boot 4.1.2](https://spring.io/blog/2026/10/23/spring-boot-4-1-2-available-now/)
- [Spring Boot 4.2.0-RC1](https://spring.io/blog/2026/10/23/spring-boot-4-2-0-RC1-available-now/)
- [Vert.x 5.1.6](https://vertx.io/blog/eclipse-vert-x-5-1-6)
- [Hibernate Reactive releases](https://hibernate.org/reactive/releases/)
- [Quarkus 4.0 released](https://quarkus.io/blog/quarkus-4-0-released/)
- [Node.js Nov 2026 security releases](https://nodejs.org/ja/blog/vulnerability/november-2026-security-releases)
- [oss-security: Node.js Dec 2026 announcement](https://openwall.com/lists/oss-security/2026/12/02/2)
- [PostgreSQL 18.7 etc. released](https://www.postgresql.org/about/news/postgresql-187-1712-1616-1520-and-1425-released-3442/)
- [Phoronix: PostgreSQL 52 CVEs](https://phoronix.com/news/PostgreSQL-52-CVEs)
- [HeroDevs: PostgreSQL CVE-2026-6460](https://www.herodevs.com/blog-posts/postgresql-cve-2026-6460-type-confusion-rce-52-cves)
- [Oracle CPU Oct 2026](https://www.oracle.com/security-alerts/cpuoct2026.html)
- [Redis release notes (Releasebot)](https://releasebot.io/updates/redis)
- [Red Hat Kafka digest Nov 2026](https://developers.redhat.com/blog/2026/12/02/kafka-monthly-digest-november-2026)
- [Kubernetes 1.38 what's new](https://computingforgeeks.com/kubernetes-1-38-whats-new/)
- [AWS pre-re:Invent 2026](https://awsfundamentals.com/blog/aws-pre-invent-2026)
- [Expo SDK 56](https://expo.dev/changelog/sdk-56)
