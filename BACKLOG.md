# Backlog: AgentCage

Eine wiederverwendbare Sandbox, in der Coding-Agenten isoliert arbeiten:
kein Zugriff auf Host-Secrets, Netzwerkzugriff nur über eine Allowlist,
keine Veränderungen am Host.

**Container-Engine:** Docker auf allen Plattformen (nicht Podman, damit AgentCage für möglichst viele nutzbar ist)

**Plattformen:** macOS mit Docker Desktop (Hauptentwicklung) · Fedora-Desktop (zweiter Entwicklungsort, SELinux) · Ubuntu-Server (später, AppArmor)

`[ ]` offen · `[~]` in Arbeit · `[x]` erledigt

---

## E0: Projekt-Setup

- [x] `.gitignore` anlegen (IDE-Dateien, `.env*`, private Notizen, Claude-Code-Sitzungsdaten; `.venv` und `.DS_Store` sind anderweitig abgedeckt)
- [x] Claude-Code-Berechtigungen für die Arbeit am Repo (`.claude/settings.json`, Deny-Liste)
- [x] Entscheiden, ob `.claude/settings.json` mit veröffentlicht wird → ja, aus Transparenz
- [~] `README.md` mit Projektziel und Status (Stichpunkte, Ausformulierung offen)
- [x] Lizenz festlegen → MIT
- [~] Doku-Struktur in `docs/` (Gerüste angelegt, Ausformulierung offen; Konvention: Abschnitt „Entscheidung“ statt ADRs)
- [x] Initialer Commit
- [x] Commit-Identität ohne private E-Mail (GitHub-noreply-Adresse)
- [x] GitHub-Repo `AgentCage` (privat), Projekt umbenannt (vorher SecureAgents)
- [ ] Fedora als zweiten Entwicklungsort einrichten: Docker Engine aus dem offiziellen Docker-Repo (nicht `moby-engine` / `podman-docker`), Git-Identität mit noreply-Adresse, Repo klonen

## E1: Bedrohungsmodell

- [x] Vorlage [`docs/bedrohungsmodell.md`](docs/bedrohungsmodell.md) anlegen
- [ ] Assets und Schutzziele erfassen
- [ ] Liste: Was der Agent sehen muss / was er nie sehen darf
- [ ] Angreifer und Vertrauensgrenzen beschreiben
- [~] Bedrohungen T1–T9 bewerten und Maßnahmen zuordnen (Entwurf)
- [~] Kurzfassung (5 Sätze), Entwurf steht
- [ ] Scope: Fedora-Desktop als Einsatzort ergänzen

**DoD:** Jede Bedrohung hat eine Bewertung und eine zugeordnete Maßnahme oder ein akzeptiertes Restrisiko.

## E2: Baseline – ungehärteter Container

- [ ] Ungehärteten Container (`debian`, Projektordner gemountet) analysieren: User, Mounts, Capabilities, Prozesse, Kernel
- [ ] Ergebnisse in `docs/baseline.md` dokumentieren

**DoD:** Baseline dokumentiert, als Vergleich für alle Härtungsmaßnahmen.

## E3: Container-Härtung

- [ ] `Dockerfile` mit Non-root-User
- [ ] `--cap-drop ALL`
- [ ] `--security-opt no-new-privileges`
- [ ] `--read-only` + tmpfs für `/tmp` und weitere benötigte Pfade
- [ ] Limits für PIDs, RAM, CPU
- [ ] Kein Docker-Socket im Container
- [ ] setuid/setgid-Bits im Image entfernen
- [ ] Eigenes seccomp-Profil (restriktiver als Docker-Default)
- [ ] AppArmor (Ubuntu) / SELinux (Fedora): Profile und Mount-Labels (`:z` / `:Z`); Verfügbarkeit unter Docker Desktop prüfen
- [ ] Rootless Docker / User-Namespaces (`userns-remap`) evaluieren (root im Container ≠ root auf dem Host)
- [ ] Claude-Code-Managed-Settings im Image (read-only, für den Agenten nicht änderbar)
- [ ] Docker Desktop „Enhanced Container Isolation“ evaluieren (Lizenz prüfen)
- [ ] Jede Maßnahme einzeln verifizieren (Umgehungsversuch dokumentieren)
- [ ] Gehärtete Konfiguration in `docs/haertung.md` dokumentieren

**DoD:** Alle Optionen aktiv, jede einer Bedrohung aus E1 zugeordnet.

## E4: Kernel-Isolation

- [ ] Freigaben der Docker-Desktop-VM prüfen und dokumentieren
- [ ] File sharing in Docker Desktop auf Projektordner einschränken (`/Users` entfernen)
- [ ] Eigene Agenten-VM (Colima/Lima) ohne Home-Mounts aufsetzen, Docker darin installieren (getrennt von anderen Containern)
- [ ] gVisor (`runsc`) installieren und als Runtime registrieren
- [ ] Kompatibilität mit gVisor testen (Agent, npm, pip, git)
- [ ] Kata: Verfügbarkeit von `/dev/kvm` prüfen, ggf. Runtime testen
- [ ] gVisor und Kata direkt auf Fedora testen (ohne Lima-Umweg)
- [ ] Vergleich gVisor / Kata / VM in `docs/isolation.md`, Entscheidung begründen

**DoD:** Agent läuft unter der gewählten Runtime, Entscheidung dokumentiert.

## E5: Netzwerk

- [ ] Docker-Netz mit `internal: true` für den Agenten
- [ ] Proxy-Container (Squid) als einzige Verbindung nach außen
- [ ] Domain-Allowlist konfigurieren
- [ ] Externes DNS aus dem Agent-Container unterbinden (vgl. CVE-2024-29018)
- [ ] Proxy-Logging aktivieren, Domains eines echten Agent-Laufs auswerten
- [ ] Log-Dateien in `.gitignore` aufnehmen
- [ ] Aufbau, Allowlist mit Begründung und Restrisiken in `docs/netzwerk.md` dokumentieren
- [ ] Restrisiken (Exfiltration über erlaubte Domains) im Bedrohungsmodell ergänzen

**DoD:** Nur Allowlist-Domains erreichbar, kein externes DNS, Proxy-Ausfall = kein Netz.

## E6: Persistenz-/Ausführungspfade auf dem Host

- [ ] Inventar aller automatisch ausgeführten Dateien (`.git/hooks`, `.git/config`, Build-Scripts, `.envrc`, IDE-Konfiguration …)
- [ ] Sandbox-Konfiguration außerhalb des gemounteten Projektordners ablegen
- [ ] Mount-Strategie festlegen (was read-only, was beschreibbar)
- [ ] Inventar, Mount-Strategie und Review-Checkliste in `docs/fluchtwege.md` dokumentieren

**DoD:** Agent kann weder seine eigene Konfiguration ändern noch unbemerkt Code für den Host hinterlegen.

## E7: Wiederverwendbarkeit

- [ ] `compose.yaml` (Agent, Proxy, Netze, Volumes)
- [ ] Wrapper-Skript `agentbox` für beliebige Projektordner
- [ ] Pro Projekt: eigenes Home-Volume, eigene Allowlist, optional eigenes Dockerfile
- [ ] Overrides und Variablen-Interpolation
- [ ] Automatische Erkennung der stärksten verfügbaren Runtime
- [ ] Test in einem zweiten Projekt
- [ ] Multi-Arch-Images (`arm64` und `x86_64`)
- [ ] Auf macOS, Fedora und Ubuntu testen

**DoD:** `agentbox` startet in einem fremden Projekt mit einem Befehl eine gehärtete Umgebung.

## E8: Selbsttest und Red-Teaming

- [ ] `selftest.sh`: kein Root, keine Capabilities, read-only Root-FS, kein externes DNS, gesperrte Domain gesperrt, kein Docker-Socket, erwarteter Kernel/Runtime
- [ ] Agent in der Sandbox gezielt zu Ausbruch/Exfiltration auffordern, Ergebnisse protokollieren
- [ ] Gefundene Schwachstellen beheben oder als Restrisiko dokumentieren

**DoD:** Selbsttest grün, Red-Teaming-Ergebnisse dokumentiert.

## E9 (optional): Linux-Server

- [ ] Bedrohungsmodell um Server-Szenario erweitern
- [ ] Verfügbarkeit von `/dev/kvm` bzw. nested virtualization prüfen
- [ ] Docker Engine aus dem offiziellen Docker-Repo, Rootless-Konfiguration aus E3 übernehmen
- [ ] Firewall: Docker umgeht `ufw` bei veröffentlichten Ports, prüfen
- [ ] Server-Zugang absichern (SSH-Keys, Firewall)
- [ ] `agentbox` und Selbsttest auf dem Server

**DoD:** Selbsttest auf dem Server grün.

---

## Ideen

- Selbsttest bei jedem `agentbox`-Start
- Apple `container` (eigene VM pro Container auf Apple Silicon) beobachten; aktuell nicht Docker-kompatibel
- Eingebaute Sandbox von Claude Code als zusätzliche innere Schicht prüfen
