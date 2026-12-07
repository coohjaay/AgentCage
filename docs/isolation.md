# Kernel-Isolation

## Ausgangslage
- Docker Desktop: alle Container teilen den Kernel der Docker-Desktop-VM
- Standardfreigaben der VM zum Host:
- gVisor/Kata nicht direkt unter macOS → eigene Linux-VM (Lima) nötig

## Vergleich

| | runc (Docker Desktop) | gVisor | Kata | eigene VM (Lima) |
|---|---|---|---|---|
| Eigener Kernel | | | | |
| Angriffsfläche | | | | |
| Performance | | | | |
| Kompatibilität (npm, pip, git, Agent) | | | | |
| Aufwand auf macOS | | | | |

## Tests
- `uname -r`, `dmesg` je Runtime:
- `/dev/kvm` in der Lima-VM:
- Was ging kaputt:

## Entscheidung
- Gewählt:
- Alternativen:
- Begründung:
