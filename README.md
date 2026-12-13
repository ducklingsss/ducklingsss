# KIRILL ENGRAF

Novosibirsk, Russia · engraf2100@gmail.com · [github.com/ducklingsss](https://github.com/ducklingsss)

---

## EDUCATION

**Siberian State University of Geosystems and Technologies (SSUGT)** — Novosibirsk, Russia  
*Information Systems and Technologies*, 3rd year

**School 21 (Sber)** — Novosibirsk campus  
Main curriculum · project-based, peer-to-peer coding school focused on Go, backend engineering, and practical software development

---

## EXPERIENCE

**Go Developer** — Electronic Information Environment for Students, SSUGT  
*Mar 2026 – Oct 2026*

- Worked as a Go developer on the university's electronic information environment for students, serving ~10,000 users.
- Built the authentication service and implemented the student personal account and student portfolio modules.
- Containerized Go services with Docker and deployed them to the university's server environment.

---

## PROJECTS

**NetReach — Network Reachability Analyzer** · Go · [github.com/ducklingsss/netreach](https://github.com/ducklingsss/netreach)

- Built a CLI tool for static network reachability analysis: given source/destination IP, protocol, and port, it returns `ALLOWED` / `DENIED` / `UNREACHABLE` and the full packet path across devices.
- Implemented a strict config parser for router/firewall configs with `file:line` error reporting and duplicate-device detection.
- Designed a network model with precomputed indexes (`device name → device`, `interface IP → device`) to resolve next-hops in O(1).
- Implemented longest-prefix-match routing and direct-subnet detection using `netip.Prefix`.
- Implemented ACL evaluation with first-match semantics, implicit deny, wildcard `any` and port matching, plus explicit-vs-implicit deny diagnostics.
- Added routing-loop detection via a per-request visited set; the engine is read-only and safe for concurrent use.
- Designed a testable CLI entry point (`run(args, stdout, stderr) int`) with distinct exit codes (`0=ALLOWED`, `1=DENIED`, `2=UNREACHABLE`, `3=error`) and a `-v` diagnostic flag; covered parser, routing, ACL, engine, and CLI with unit tests; used `go vet` and `go test -race` as a quality gate.
- Tech: Go 1.22, standard library only (`flag`, `net/netip`, `bufio`, `testing`); no external dependencies.

---

## TECHNICAL SKILLS

**Languages:** Go, SQL  
**Backend & data:** PostgreSQL, Redis, ClickHouse, Kafka, RabbitMQ  
**Infrastructure:** Docker, Kubernetes, Prometheus, Grafana, Linux, Git  
**Concepts:** Networking (TCP/IP, routing, ACL), algorithms and data structures, unit testing, race testing, concurrency (goroutines), CLI design

---

## LANGUAGES

Russian — native · English — B2 (upper-intermediate)
