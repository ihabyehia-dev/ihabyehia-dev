# Ihab Yehia

**Computer Science student | Open-source contributor | Java backend & applied AI**

Second-year Computer Science student at Beirut Arab University, pursuing the Artificial Intelligence track and participating in the ACM AI track. I build backend applications, evidence-oriented AI prototypes, and database-backed software, with an emphasis on reliability, regression testing, and clear technical documentation.

Currently seeking software engineering, backend development, and AI internship opportunities.

## Open-source contributions

**8 merged upstream pull requests across 4 external repositories** as of December 20, 2026. These are contributions accepted into projects outside my own GitHub account.

### Accepted contributions

#### Apache Camel — Reactive executor concurrency

[PR #32026](https://github.com/apache/camel/pull/32026) · [Merge commit](https://github.com/apache/camel/commit/235e363cae724fe56eb71cc1a9948571d03be774) · Merged December 16, 2026 (UTC)

- Removed redundant `volatile` modifiers from three thread-confined worker fields while preserving shared atomic statistics.
- Added regression coverage for platform and virtual thread isolation, nested synchronous execution, task ordering and exactly-once execution.
- Reported Maven verification: **9 tests passed**, with no failures, errors or skipped tests.
- Conducted preliminary JMH benchmarking on JDK 25; documented inconclusive results without claiming a performance improvement. Maintainer Claus Ibsen reviewed the thread-confinement reasoning, approved and merged the contribution.

#### Kestra — Prometheus plugin

[PR #84](https://github.com/kestra-io/plugin-prometheus/pull/84) · [Merge commit](https://github.com/kestra-io/plugin-prometheus/commit/1ac476b8258aa8299ae95c56bd488fc9605b6b81) · Merged December 14, 2026

- Implemented a Java `Scrape` task that retrieves metrics directly from Prometheus-compatible exporters, without requiring a Prometheus server or PromQL query.
- Added text exposition parsing, streaming Ion storage, `STORE`, `FETCH` and `FETCH_ONE` modes, authentication, custom headers, proxy/TLS options, and bounded request and sample limits. No new production dependencies were introduced.
- Added 23 parser and task tests. Reported validation includes 26 tests passing on each of Kestra 1.3.39 and 2.0.15, 25 documentation rules passing, and a live local exporter test.
- A [maintainer-posted QA report](https://github.com/kestra-io/plugin-prometheus/pull/84#issuecomment-7589994851) recorded **99/99 scenarios passing** across Kestra 1.3.50, 2.0.15 and 2.1.0 on an earlier reviewed revision of the PR.

#### Apache Camel — JCR component

[PR #31753](https://github.com/apache/camel/pull/31753) · [Merge commit](https://github.com/apache/camel/commit/5a97b47fbc87f6b2d112c8b78ba64566387f5d21) · Merged December 12, 2026

- Corrected JCR numeric property conversion for `Integer`, `Long`, `Double` and `BigDecimal`.
- Improved recovery after listener registration failures and session lifecycle management.
- Added 14 regression tests; the component verification run reported **30 tests passed**, with no failures, errors or skipped tests.

#### Sotto — status pages and production web reliability

- [PR #1067](https://github.com/getsotto/sotto/pull/1067) · [Merge commit](https://github.com/getsotto/sotto/commit/8d0b4005a3dd921b51481157a2847930ff9e2a61) · December 16, 2026 — Added production Caddyfile smoke tests for HTTPS homepage delivery, security headers and `/health` routing, using local fixtures and an existing CI Caddy build. The rebased PR passed its required GitHub Actions checks.
- [PR #1063](https://github.com/getsotto/sotto/pull/1063) · [Merge commit](https://github.com/getsotto/sotto/commit/60eb0de6627be46f7d7db1617c3945d404f4cfff) · December 15, 2026 — Displayed ongoing incidents ahead of resolved history while preserving newest-first order and distinct empty/unavailable feed handling, with regression tests.
- [PR #970](https://github.com/getsotto/sotto/pull/970) · [Merge commit](https://github.com/getsotto/sotto/commit/2ea3dd59ffde3938fc528f82a832fbc767e28763) · December 10, 2026 — Fixed Python uptime-history calculations to exclude future-dated samples, with regression coverage for date boundaries and unmeasured history.
- [PR #963](https://github.com/getsotto/sotto/pull/963) · [Merge commit](https://github.com/getsotto/sotto/commit/73d04e89eff7a6477d4aac6f06b8434e2732f06c) · December 8, 2026 — Added explicit error handling for missing or unreadable incident files, preserving the existing generated page, with command-line regression tests.

#### Sotto Access — Java/Spring Boot application

[PR #50](https://github.com/getsotto/sotto-access/pull/50) · [Merge commit](https://github.com/getsotto/sotto-access/commit/24e8832c05171ac3f668a19a43bedea5972ca58c) · Merged December 5, 2026

Implemented copying published environment links with clipboard fallbacks and Java/JavaScript regression tests.

### Active upstream pull requests

The following are proposed changes, not accepted upstream functionality. Status checked December 20, 2026.

<details>
<summary>View 10 open upstream pull requests</summary>

| Pull request | Proposed change |
| --- | --- |
| [Apache Wicket #2131](https://github.com/apache/wicket/pull/2131) | Recover DBSC cross-origin page navigations safely while preserving same-origin credential checks; includes regression tests. |
| [Google Error Prone #6445](https://github.com/google/error-prone/pull/6445) | Improve redundant-semicolon detection around Lombok-generated members and preserve required semicolons. |
| [Apache Maven #14231](https://github.com/apache/maven/pull/14231) | Reuse compatible completed prerequisites in lifecycle fork planning; add unit and integration regression coverage. |
| [Meta Java Business SDK #503](https://github.com/meta/facebook-java-business-sdk/pull/503) | Normalize postal codes by country while preserving existing hashed values. |
| [OpenMRS Core #6859](https://github.com/openmrs/openmrs-core/pull/6859) | Enforce configured maximum patient-search results and test pagination boundaries. |
| [OpenMRS REST #783](https://github.com/openmrs/openmrs-module-webservices.rest/pull/783) | Preserve patient-search pagination and living-patient filtering under configured limits. |
| [OpenMRS Core #6860](https://github.com/openmrs/openmrs-core/pull/6860) | Prevent a null-pointer exception in patient identifier validation. |
| [OpenMRS Core #6858](https://github.com/openmrs/openmrs-core/pull/6858) | Add a permission-aware patient age-range search API; pagination and deceased-patient age handling remain under review. |
| [OpenMRS Core #6857](https://github.com/openmrs/openmrs-core/pull/6857) | Replace selected untyped Hibernate HL7 DAO queries with typed query APIs. |
| [Sotto #1109](https://github.com/getsotto/sotto/pull/1109) | Document blank environment-template generation, missing-name checks and internationalized README updates. |

</details>

## Featured projects

### [CATCH](https://github.com/ihabyehia-dev/CATCH)

**Python · Static analysis · Developer tooling**

Early-alpha, local-first software analysis platform. Implemented deterministic AST analysis, dependency graphs and cycle detection, static control-flow and complexity metrics, versioned JSON reports, bounded repository analysis and a persistent syntax cache. AI test generation, test execution and coverage are planned, not implemented.

### [CampaignIQ](https://github.com/ihabyehia-dev/CampaignIQ)

**Python · SQLite · Agent workflows**

Advertising intelligence prototype with evidence retrieval, constrained budget optimization, independent numerical auditing and human-approved exports. Built for HackerRank Orchestrate (December 2026).


### [MAKINA / MechIQ](https://github.com/ihabyehia-dev/MechIQ)

**Python · AI-assisted workflows · Evidence modeling · Web development**

An interactive automotive research prototype that separates user-reported evidence from unconfirmed diagnostic hypotheses.

- Structured vehicle context, diagnostic trouble-code parsing, adaptive interviews, and session corrections.
- Deterministic safety screening, evidence provenance, and bounded conversation memory.
- Local web interface with optional Ollama conversation and Brave Search integration, source-linked responses, and an explicit offline mode.
- Cross-platform Python CI, Chromium browser acceptance tests, and CodeQL checks passed for the reviewed [PR #34](https://github.com/ihabyehia-dev/MechIQ/pull/34) revision. The PR reports 166 local Python tests passing.

[Python CI](https://github.com/ihabyehia-dev/MechIQ/actions/runs/49291660228) · [Browser CI](https://github.com/ihabyehia-dev/MechIQ/actions/runs/49291660242) · [CodeQL](https://github.com/ihabyehia-dev/MechIQ/actions/runs/49291651388)

Research preview only: live model and search behavior remain unverified; it is not a validated diagnostic or roadworthiness system.

### Additional engineering projects

| Project | Engineering focus |
| --- | --- |
| [IRONFIT](https://github.com/ihabyehia-dev/IRONFIT-Gym-Membership-Website) | PHP/MySQL gym membership and class booking demo; transactions and row locking protect class capacity. |
| [StudyShelf](https://github.com/ihabyehia-dev/StudyShelf-Student-Marketplace_PROJECT) | PHP/MySQL student catalog with prepared queries, search, filtering, favorites, and role-based administration. |
| [Hospital Emergency Triage System](https://github.com/ihabyehia-dev/Hospital-System-PROJECT.java) | Educational Java simulation using custom FIFO and stable-priority linked queues, with an automated test runner. |
| [Banking Management System](https://github.com/ihabyehia-dev/Banking-Management-System-project) | Java OOP simulation using integer-cent arithmetic, validated transactions, and local file persistence. |

## Technical skills

| Area | Tools and techniques used in my work |
| --- | --- |
| Programming | Java, Python, C, C++, PHP, JavaScript, SQL |
| Backend & databases | Spring Boot, Hibernate/JPA, REST APIs, MySQL |
| AI engineering | Structured agent workflows, evidence modeling, optional LLM integration, deterministic validation |
| Testing & reliability | JUnit, Python unittest, JMH benchmarking, concurrency regression tests, integration, browser and smoke testing |
| Build & development | Git, GitHub, Maven, Gradle, Docker, GitHub Actions, Linux/WSL |
| Observability & security | Prometheus exposition parsing, HTTPS/TLS, HTTP security headers, input validation |
| Web | HTML, CSS, JavaScript |

## Education & coursework

**Beirut Arab University** — Computer Science, second year; Artificial Intelligence track. ACM AI track member.

<details>
<summary>University lab collections</summary>

| Collection | Contents |
| --- | --- |
| [Java University Labs](https://github.com/ihabyehia-dev/Java-University-Labs) | 10 labs: arrays, linked lists, recursion, stacks and queues. |
| [C and C++ University Labs](https://github.com/ihabyehia-dev/Clang-cpplang-University-Labs) | 11 labs with source code, headers and sample datasets. |
| [Web Programming Labs](https://github.com/ihabyehia-dev/Web-Programming-Labs) | 6 labs covering HTML, CSS and JavaScript. |
| [SQL University Labs](https://github.com/ihabyehia-dev/SQL-University-Labs) | 2 database and SQL coursework documents. |

</details>

## Certifications & competitions

- **HackerRank Orchestrate — December 2026:** Certificate of Achievement for building and deploying an AI agent; final rank 2,458 of 4,459.
- **HackerRank Software Engineer Intern Skills Certification — November 2026.**

## Contact

Open to software engineering and AI internship opportunities, technical collaboration, and open-source work.

[Email me](mailto:ihabyehia06@gmail.com)
