# Sathiyaseelan S

**Java Production Support Engineer (L2/L3)** · Chennai, India

Open to Java Production / Application Support (L2/L3) roles in Chennai or remote within India.

I keep production applications running: incident triage, root-cause analysis, log investigation, batch and job monitoring, and release and disaster-recovery support for Java systems in banking, payments and healthcare. On every incident and every contribution I read the existing system and its rules first, reproduce before fixing, keep the change small, and verify with tests and CI before calling it done.

## What I work on

- **Production support (L2/L3)** — incident management, RCA, and problem follow-through until closure
- **Application investigation** — Java and Spring applications on Tomcat, REST API failures, database checks
- **Monitoring and logs** — ELK log analysis, Kafka and Autosys job and batch monitoring
- **Change and release** — ServiceNow and JIRA incident workflow, release support, DR drills

## Stack

**Languages and frameworks:** Java, Spring MVC, Python, Shell, Angular, SQL
**Data and messaging:** Oracle, PostgreSQL, MySQL, Kafka, ELK
**Operations:** Linux, Tomcat, Autosys, ServiceNow, JIRA, GitHub

## Open-source contributions

Thirteen merged pull requests in external projects as of December 2026. Selected work:

| Project | Change |
| --- | --- |
| [apache/seatunnel #14265](https://github.com/apache/seatunnel/pull/14265) | Gong source connector |
| [jenkinsci/pipeline-dora-metrics-plugin #108](https://github.com/jenkinsci/pipeline-dora-metrics-plugin/pull/108) | Keep recovery time stable when builds overlap |
| [lelianto/dbraft #161](https://github.com/lelianto/dbraft/pull/161) | Configurable gzip compression across engines |
| [mhnuk2007/finsim #485](https://github.com/mhnuk2007/finsim/pull/485) | Stale IN_PROGRESS recovery in the API contract and catalogue |
| [mhnuk2007/finsim #416](https://github.com/mhnuk2007/finsim/pull/416) | Incomplete result when Live skips required balance assertions |
| [mhnuk2007/finsim #415](https://github.com/mhnuk2007/finsim/pull/415) | Accessible names for Roadmap link and clock text |
| [mhnuk2007/finsim #414](https://github.com/mhnuk2007/finsim/pull/414) | Exclude missing Cockpit bundles from SPA fallback |
| [mhnuk2007/finsim #413](https://github.com/mhnuk2007/finsim/pull/413) | Preserve Cockpit query parameters on trailing-slash redirect |

## Research

- [Detecting Shaded Java Libraries by Bytecode Fingerprint: A Proof of Concept](https://doi.org/10.5281/zenodo.25756656), preprint version 2, December 2026. DOI: [10.5281/zenodo.25756656](https://doi.org/10.5281/zenodo.25756656)
- Code and test record: [shaded-jar-origin](https://github.com/sathiya6060/shaded-jar-origin), Apache-2.0. On one Maven Shade fat jar with seven relocated libraries, the tool found 7 of 7. Four free scanners I tested on the same jar found none of the seven.
- ORCID iD: [0009-0008-5211-8437](https://orcid.org/0009-0008-5211-8437)

## Current work

- Contributing to open-source projects in Java, Python, Shell, SQL and TypeScript
- Building [shaded-jar-origin](https://github.com/sathiya6060/shaded-jar-origin), which finds shaded Java libraries in fat jars by bytecode fingerprint, even after package relocation and metadata removal
- Pull requests under review: [awslabs/visual-asset-management-system #3162](https://github.com/awslabs/visual-asset-management-system/pull/3162), [microprofile/microprofile-open-api #788](https://github.com/microprofile/microprofile-open-api/pull/788), [valkey-io/valkey-glide #8461](https://github.com/valkey-io/valkey-glide/pull/8461)
- Reported [apache/netbeans #9963](https://github.com/apache/netbeans/issues/9963): a Maven single nested test run uses the outer class name, so Surefire runs 0 tests
- Writing production-support checklists and RCA playbooks from real incident experience

---

Commits are GPG-signed. ORCID iD: [0009-0008-5211-8437](https://orcid.org/0009-0008-5211-8437)
