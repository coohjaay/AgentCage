# Kernel-Isolation

## Ausgangslage
- Container teilen sich immer einen Kernel: auf macOS den der Docker-Desktop-VM, unter Linux den des Hosts
- Die Docker-Desktop-VM existiert aus technischer Notwendigkeit (macOS hat keinen Linux-Kernel), wirkt aber als zusätzliche Grenze zum Mac
- Unter Linux fehlt diese Grenze → Kernel-Isolation muss bewusst ergänzt werden
- In Docker Desktop teilt sich der Agent die VM mit allen anderen Containern (z. B. Datenbanken anderer Projekte)
- Standardfreigaben der VM zum Host:
- gVisor/Kata nicht direkt unter macOS → eigene Linux-VM (Lima/Colima) nötig

## Vergleich

| | runc (Standard) | gVisor | Kata | eigene VM (Lima/Colima) |
|---|---|---|---|---|
| Eigener Kernel | nein | nachgebaut (User-Space) | ja, pro Container | ja, pro VM |
| Art der Grenze | Namespaces/cgroups | Software | Hardware-Virtualisierung | Hardware-Virtualisierung |
| Angriffsfläche | | | | |
| Performance | | | | |
| Startzeit | | | | |
| Kompatibilität (npm, pip, git, Agent) | | | | |
| Voraussetzung | – | – | `/dev/kvm` | Virtualisierung auf dem Host |
| Aufwand auf macOS | | | | |
| Aufwand auf Linux | | | | |

## Weitere Alternativen (nicht im Fokus)
- **Firecracker:** Mini-VMs, auch als Unterbau für Kata
- **Apple `container`:** jeder Container in eigener VM auf Apple Silicon; nicht Docker-kompatibel → siehe Ideen im Backlog
- **Sysbox:** stärkere Container-Trennung ohne VM (Grundlage von Docker „Enhanced Container Isolation“)
- **Prozess-Sandboxen:** bubblewrap, firejail, nsjail, Landlock (Linux), Seatbelt (macOS), Sandbox von Claude Code
- **Cloud-Umgebungen:** Codespaces, Daytona, E2B; stärkste Trennung vom eigenen Rechner, aber Code liegt bei Dritten

## Empfehlung (vorläufig, vor den Tests)

| | Standard | stärkster Modus |
|---|---|---|
| **macOS** | Docker Desktop, gehärtet, File sharing auf Projektordner eingeschränkt | eigene Agenten-VM (Colima/Lima) ohne Home-Mounts + gVisor |
| **Linux** | Rootless Docker + gVisor | zusätzlich Kata, wenn `/dev/kvm` vorhanden |

- gVisor als Linux-Standard: braucht keine Hardware-Virtualisierung, läuft auch auf Cloud-Servern ohne KVM → passt für eine Vorlage
- Kata auf macOS nicht empfohlen: verschachtelte Virtualisierung, hoher Aufwand, wenig Gewinn gegenüber eigener VM + gVisor
- `agentbox` wählt automatisch die stärkste verfügbare Runtime (E7)

## Tests
- `uname -r`, `dmesg` je Runtime:
- `/dev/kvm` in der Lima-VM:
- Was ging kaputt:

## Entscheidung
- Gewählt:
- Alternativen:
- Begründung:
