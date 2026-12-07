# SecureAgents

Sandbox für KI-Coding-Agenten.

## Ziel
- Agenten arbeiten isoliert in einem Container
- Kein Zugriff auf Secrets des Hosts
- Netzwerk nur über eine Domain-Allowlist
- Keine Veränderungen am Host
- Defense in Depth: mehrere unabhängige Schutzschichten

## Status
- In Arbeit, Etappe E0 (Projekt-Setup)
- Noch nicht einsatzbereit
- Fortschritt: [BACKLOG.md](BACKLOG.md)

## Zielplattformen
- macOS mit Docker Desktop (primär)
- Linux-Server (später)

## Geplante Schutzschichten
- Container-Härtung (Non-root, keine Capabilities, read-only, Limits, seccomp, AppArmor)
- Kernel-Isolation (gVisor / Kata / VM)
- Internes Netz + Proxy mit Allowlist, kein externes DNS
- Schutz vor Ausführungspfaden auf dem Host (Git-Hooks, Build-Scripts …)
- Regeln im Agenten selbst (Claude Code Managed Settings)
- Selbsttest

## Dokumentation
- [docs/](docs/README.md)
- [Bedrohungsmodell](docs/bedrohungsmodell.md)

## Lizenz
- MIT, siehe [LICENSE](LICENSE)
