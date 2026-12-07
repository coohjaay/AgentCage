# Container-Härtung

## Maßnahmen

| Maßnahme | Schützt gegen (T#) | Verifiziert durch | Nebenwirkungen |
|---|---|---|---|
| Non-root-User | | | |
| `--cap-drop ALL` | | | |
| `no-new-privileges` | | | |
| `--read-only` + tmpfs | | | |
| Limits (PIDs, RAM, CPU) | | | |
| Kein Docker-Socket | | | |
| setuid/setgid-Bits entfernt | | | |
| seccomp (eigenes Profil) | | | |
| AppArmor-Profil | | | |
| User-Namespaces / `userns-remap` | | | |
| Claude-Code-Managed-Settings (read-only) | | | |
| Enhanced Container Isolation | | | |

## Umgehungsversuche
-

## Entscheidung
- Gewählt:
- Alternativen:
- Begründung:
