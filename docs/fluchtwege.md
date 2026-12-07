# Ausführungspfade auf dem Host

## Inventar
Dateien, die Code auf dem Host ausführen können, sobald dort gearbeitet wird:

| Datei / Mechanismus | Ausgelöst durch | Gegenmaßnahme (Mount / Review) |
|---|---|---|
| `.git/hooks/*` | | |
| `.git/config` (`core.fsmonitor`, `core.hooksPath`, `core.sshCommand`, Aliase) | | |
| `package.json` Scripts (`postinstall` …) | | |
| `Makefile` | | |
| `.envrc` (direnv) | | |
| `.vscode/tasks.json`, `.vscode/settings.json` | | |
| `.idea/` | | |
| `.claude/settings.json` im Projekt | | |

## Mount-Strategie
- read-only:
- beschreibbar:
- Sandbox-Konfiguration liegt außerhalb des Projektordners

## Review-Checkliste vor Übernahme von Agent-Ergebnissen
- [ ] `git status` / `git diff` geprüft
- [ ] Änderungen an Dateien aus dem Inventar?
- [ ] Neue Abhängigkeiten / Install-Scripts?
-

## Entscheidung
- Gewählt:
- Alternativen:
- Begründung:
