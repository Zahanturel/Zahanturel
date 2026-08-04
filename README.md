# Zahan Turel

Backend and distributed systems engineer. Go, Java, Python. Based in Surat, India. Open to remote roles.

I build infrastructure: data pipelines that survive dirty inputs, cryptographic authorization for autonomous agents, and observability that makes failures legible.

---

## Upstream contributions

| Project | Contribution | Status |
|---|---|---|
| [quarkusio/quarkus](https://github.com/quarkusio/quarkus/pull/54038) | `#54038` — flat-field MDC JSON logging (`quarkus.log.console.json.mdc.flat-fields`) | Merged |
| [opensearch-project/opensearch-api-specification](https://github.com/opensearch-project/opensearch-api-specification/pull/1106) | `#1106` — API specification correction | Opened |

---

## ADTP / Zerith

**[zahanturel/adtp](https://github.com/Zahanturel/adtp)** — Agent Delegation and Trust Protocol. Apache 2.0. Provisional patents filed (India, US).

Cryptographic identity and delegation for AI agents. A single Go binary implementing:

- **Ed25519 identity** with UCAN-based delegation chains
- **RESTRICT mode** — privilege escalation is structurally impossible, not policy-prevented. A delegate cannot mint authority it was not granted, by construction rather than by check.
- **Provably-complete cascade revocation** — revoking a parent capability invalidates every descendant in the chain, verifiably.

The design problem: as agents delegate work to sub-agents, authority must attenuate monotonically. Most agent frameworks handle this with runtime permission checks, which fail open under composition. ADTP makes over-delegation unrepresentable in the token format itself.

`v0.1.0-alpha` · [design notes and landing page](https://zahanturel.github.io/adtp)

---

## Selected work

**Fintech data infrastructure** — Backend engineering internship, Multiplus Financial Services (Jan–Jun 2026). Java, Quarkus, MySQL, OpenSearch.
- NAV ingestion pipeline handling 17M+ records with deduplication and full audit trail
- Composite fund ranking engine
- Production ELK/OpenSearch observability stack, MDC-keyed structured logging through Fluent Bit
- TOTP multi-factor authentication

**Records digitization for Zoroastrian fire temples** — Recipient, Emergent Ventures grant (2026).
- [gotiadarian.com](https://gotiadarian.com) — live archive, proof of concept
- WhatsApp-native booking and ceremony management system (Python, FastAPI, PostgreSQL, WhatsApp Cloud API). 115 tests passing.
- Second deployment in progress

**[practical-exam-system](https://github.com/Zahanturel/practical-exam-system)** — Constraint-satisfaction assignment engine for examination scheduling. Live and in use at Sarvajanik College of Engineering and Technology.

**[quarkus-structured-logging](https://github.com/Zahanturel/quarkus-structured-logging)** — Reference implementation of a production MDC logging contract for Quarkus. Fluent Bit to OpenSearch 2.x, docker-compose.

---

## Stack

**Languages** Go · Java · Python · SQL · TypeScript
**Backend** Quarkus · FastAPI · PostgreSQL · MySQL
**Infra** OpenSearch · Fluent Bit · Docker · Cloudflare · GitHub Actions
**Security** Ed25519 · UCAN · capability-based authorization

---

## Contact

[Email](mailto:turelzahan10@gmail.com) · [LinkedIn](https://www.linkedin.com/in/zahanturel/)
