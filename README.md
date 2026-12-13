# Hi, I'm Kirill Engraf

Go backend developer and software engineering student at **Siberian State University of Geosystems and Technologies** (Information Systems and Technologies, 3rd year). Currently studying at **School 21** (Sber) — a project-based, peer-to-peer coding school focused on Go and backend engineering.

I enjoy building tools with clear semantics, testable interfaces, and explicit error handling. My current key project is **NetReach**, a static network reachability analyzer written in Go.

## 🔧 Featured Project

### [NetReach — Network Reachability Analyzer](https://github.com/ducklingsss/netreach) · Go

CLI tool for static network reachability analysis: given source/destination IP, protocol, and port, it returns `ALLOWED` / `DENIED` / `UNREACHABLE` and the full packet path across devices.

- Implemented a strict config parser for router/firewall configs (`device`, `interface`, `route`, `acl`) with `file:line` error reporting and duplicate-device detection.
- Designed a network model with precomputed indexes (`device name → device`, `interface IP → device`) to resolve next-hops in O(1).
- Implemented longest-prefix-match routing and direct-subnet detection using `netip.Prefix`.
- Implemented ACL evaluation with first-match semantics, implicit deny, wildcard `any` and port matching, plus explicit-vs-implicit deny diagnostics.
- Added routing-loop detection via a per-request visited set; the engine is read-only and safe for concurrent use.
- Designed a testable CLI entry point with distinct exit codes (`0=ALLOWED`, `1=DENIED`, `2=UNREACHABLE`, `3=error`) and a `-v` diagnostic flag; covered parser, routing, ACL, engine, and CLI with unit tests; used `go vet` and `go test -race` as a quality gate.
- Tech: Go 1.22, standard library only (`flag`, `net/netip`, `bufio`, `testing`); no external dependencies.

## 🎓 Education

- **Siberian State University of Geosystems and Technologies** — Information Systems and Technologies, 3rd year
- **School 21 (Sber), Novosibirsk** — main curriculum, project-based peer-to-peer coding school

## 🛠 Tech

Go, SQL · PostgreSQL, Redis, ClickHouse, Kafka, RabbitMQ · Docker, Kubernetes, Prometheus, Grafana, Linux, Git · Networking (TCP/IP, routing, ACL), unit testing, race testing, concurrency, CLI design

## 📫 Contact

- GitHub: [github.com/ducklingsss](https://github.com/ducklingsss)
- Email: engraf2100@gmail.com
