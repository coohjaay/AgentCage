# Bedrohungsmodell: AgentCage

Lebendes Dokument. Wird mit jeder Projekt-Etappe aktualisiert.

**Kürzel**

- **A**: Auswirkung
- **B**: Boundary (Vertrauensgrenze)
- **C/I/A**: Confidentiality, Integrity, Availability (Vertraulichkeit, Integrität, Verfügbarkeit)
- **CRUD**: Create, Read, Update, Delete (Anlegen, Lesen, Ändern, Löschen)
- **DNS**: Domain Name System (übersetzt Domainnamen in IP-Adressen)
- **npm**: Node Package Manager (Paket-Registry für JavaScript)
- **PyPI**: Python Package Index (Paket-Registry für Python)
- **S**: Schutzschicht
- **seccomp**: Secure Computing Mode (Filter für Systemaufrufe)
- **SELinux**: Security-Enhanced Linux
- **SSH**: Secure Shell (verschlüsselter Fernzugriff)
- **STRIDE**: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege (Kategorien von Bedrohungen)
- **T**: Threat (Bedrohung)
- **tmpfs**: temporäres Dateisystem im Arbeitsspeicher
- **VM**: Virtuelle Maschine
- **W**: Wahrscheinlichkeit

---

## 1. Kurzfassung

1. Schutz der privaten Daten vor Missbrauch oder Weitergabe sowie vor unerlaubten CRUD-Aktionen auf dem Host
2. Schutz vor fremden Personen und den Agenten selbst (durch Prompt-Injection umgelenkt oder fehlerhaft)
3. Unbefugte Nutzung von SSH-Schlüsseln, Personalien und Passwörtern sowie unautorisierte Zugriffe und Datenabfluss nach außen müssen verhindert werden
4. Einsperren statt Verbieten, Least Privilege, Defense in Depth (Agent im Container, Netz nur über Allowlist)
5. Es gibt keinen 100%igen Schutz vor Ausbruch, Falschaussagen oder Fehlern; Daten an den KI-Anbieter und Abfluss über erlaubte Domains bleiben Restrisiko

---

## 2. Scope

| Einsatzort | Beschreibung                     | Im Scope |
|---|----------------------------------|---|
| macOS mit Docker Desktop | aktueller Hauptentwicklungsort   | ja |
| Linux-Desktop | zukünftiger Hauptentwicklungsort | ja |
| Linux-Server | Produktionsumgebung              | später (E9) |

**Architektur / Datenflüsse:** *(Entwurf)*

```mermaid
flowchart LR
    subgraph HOST["Host: macOS / Fedora / Ubuntu"]
        SEC[("Secrets<br/>SSH-Keys, Tokens, Schlüsselbund")]
        PROJ["Projektordner"]
        ME(["Ich"])
        subgraph VM["Docker-Desktop-VM (nur macOS)"]
            subgraph INTERNAL["Docker-Netz internal"]
                AGENT["Agent-Container<br/>gehärtet"]
            end
            PROXY["Proxy-Container<br/>prüft Allowlist"]
            KERNEL["Linux-Kernel<br/>von allen Containern geteilt"]
        end
    end

    subgraph ALLOW["Internet: Allowlist (pro Projekt konfigurierbar)"]
        AI["KI-Anbieter"]
        REG["Paket-Registries<br/>npm, PyPI"]
        DOCS["weitere freigegebene Domains<br/>z. B. Dokumentationen"]
    end

    subgraph BLOCK["Internet: gesperrt"]
        OTHER["alle anderen Domains"]
        DNS["externes DNS"]
    end

    GH["GitHub<br/>Remote-Repo"]

    PROJ <-->|"B1: Bind-Mount"| AGENT
    AGENT -->|"B2: einziger Weg nach außen"| PROXY
    PROXY -->|"B3: erlaubt"| AI
    PROXY -->|"B3: erlaubt"| REG
    PROXY -->|"B3: erlaubt"| DOCS
    PROXY -.-x|"verweigert"| OTHER
    AGENT -.-x|"kein direkter Weg"| OTHER
    AGENT -.-x|"blockiert"| DNS
    AGENT -.-x|"kein Mount"| SEC
    PROJ -->|"B4: Review vor Übernahme"| ME
    ME -->|"B5: git commit + push"| GH
    AGENT -.-x|"kein Push, keine Zugangsdaten"| GH
    AGENT -->|"B6: Systemaufrufe<br/>nur erlaubte (seccomp)"| KERNEL

    style ALLOW stroke:#2e7d32,stroke-width:2px
    style BLOCK stroke:#c62828,stroke-width:2px,stroke-dasharray:5 5
```

- **B1 Projektordner ↔ Agent:** einziger Zugang zum Host-Dateisystem; Agent kann hier schreiben (Fluchtwege, E6)
- **B2 Agent → Proxy:** einziger Weg nach außen; internes Netz ohne Gateway
- **B3 Proxy → Internet:** nur Domains der Allowlist. Restrisiko: Zum KI-Anbieter gehen Code und Prompts raus, von Registries kommt fremder Code rein
- **B4 Projektordner → Ich:** Bevor ich etwas übernehme oder ausführe, prüfe ich mit `git diff`, was der Agent geändert hat
- **B5 Ich → GitHub:** Nur ich committe und pushe, vom Host aus und erst nach dem Review. Der Agent hat keine Git-Zugangsdaten, `github.com` steht nicht auf der Standard-Allowlist
- **B6 Agent → Kernel:** Alles, was der Agent tut (Datei öffnen, Netzwerk nutzen, Prozess starten), landet als Systemaufruf beim Kernel. Alle Container teilen sich diesen einen Kernel; auf macOS ist es der Kernel der Docker-VM, unter Linux der Kernel des Hosts. Findet der Agent einen Fehler im Kernel, kann er ausbrechen (T4). Kontrolle: seccomp lässt nur erlaubte Systemaufrufe durch, ohne Capabilities sind viele Aktionen gesperrt; später schalten gVisor oder Kata einen eigenen Kernel davor
- Grün durchgezogen = erlaubt · rot gestrichelt mit ✗ = gesperrt
- Auf Fedora/Ubuntu entfällt die VM: Container laufen direkt auf dem Host-Kernel

---

## 3. Schutzschichten (Defense in Depth)

Von innen nach außen. Fällt eine Schicht aus, greift die nächste.

| # | Schicht | Bestandteile | Art | Etappe |
|---|---|---|---|---|
| S1 | Regeln im Agenten | Claude-Code-Managed-Settings im Image, read-only | weich (Bremse) | E3 |
| S2 | Container-Härtung | non-root · `cap-drop ALL` · `no-new-privileges` · read-only + tmpfs · Limits · setuid-Bits entfernt · eigenes seccomp-Profil · AppArmor/SELinux · Rootless Docker / User-Namespaces | hart | E3 |
| S3 | Kernel-Isolation | gVisor / Kata / VM · auf macOS zusätzlich Docker-Desktop-VM | hart | E4 |
| S4 | Netzwerk | internes Netz · Proxy mit Allowlist · kein externes DNS · Logging | hart | E5 |
| S5 | Dateisystem / Mounts | nur Projektordner gemountet · kritische Teile read-only · Sandbox-Konfiguration außerhalb des Projekts · keine Git-Zugangsdaten im Container | hart | E6 |
| S6 | Mensch | Review vor Übernahme (B4) · nur ich pushe (B5) | organisatorisch | E6 |
| S7 | Überprüfung | Selbsttest · Red-Teaming · Auswertung der Proxy-Logs | Kontrolle | E8 |

---

## 4. Assets

*(Entwurf)*

| Asset | Ort (generisch) | Schutzziel (C/I/A) | Auswirkung bei Verlust |
|---|---|---|---|
| Zugangsdaten (SSH-Schlüssel, API-Keys, Tokens, Passwörter) | Home-Verzeichnis, Schlüsselbund, Umgebungsvariablen, `.env`-Dateien | C, I | hoch: Zugriff auf Server, Repos und Konten in meinem Namen |
| Browser-Daten (Cookies, gespeicherte Passwörter, Verlauf) | Browser-Profile | C | hoch: Übernahme laufender Sitzungen (Mail, GitHub, Banking) |
| Persönliche Daten (Dokumente, Fotos, Mails, Kontakte, Personalien) | Home-Verzeichnis, Cloud-Sync-Ordner | C | hoch: Verlust der Privatsphäre, Identitätsdiebstahl |
| Fremde Daten (Daten Dritter, z. B. Umfragedaten) | Projektordner, private Begleit-Repos | C | hoch: Datenschutzverstoß, Verantwortung gegenüber Dritten |
| Datenbanken (lokale Entwicklungs-DBs, Test- und Produktiv-DBs) | DB-Container und -Dienste auf dem Host, entfernte DB-Server | C, I, A | hoch: Auslesen von (Personen-)Daten, Verändern oder Löschen (`DROP`, `TRUNCATE`), Ausfall der Anwendung |
| Aktuelles Projekt (Code, Doku) | gemounteter Projektordner | I, A | mittel: über Git wiederherstellbar, aber manipulierte Dateien (Hooks, Scripts) bleiben evtl. unbemerkt |
| Andere Projekte und Repos | weitere Ordner im Home-Verzeichnis | C, I | mittel bis hoch: unveröffentlichter Code, eingeschleuste Änderungen |
| Host-System und Konfiguration | Betriebssystem, Shell-, Git- und Tool-Konfiguration | I, A | hoch: dauerhafte Hintertür, Arbeitsplatz unbrauchbar |
| Konten und Identität (GitHub, E-Mail, Ruf) | Online-Dienste, erreichbar über Zugangsdaten | I | hoch: Pushes und Nachrichten in meinem Namen, Rufschaden |
| Ressourcen (Rechenleistung, Speicher, Netz, API-Guthaben) | Host, Konto beim KI-Anbieter | A | niedrig bis mittel: Kosten, Missbrauch (z. B. Mining), Ausfall |

**Für den Agenten notwendig:**
- Projektordner (B1)
- KI-Anbieter-Zugang (via Login). Bewusste Ausnahme: das einzige Zugangsdatum in der Sandbox, liegt im Home-Volume des Projekts
- Testdatenbank: Wegwerf-DB in der Sandbox, nur Testdaten
- Testwerkzeuge, laufen im Container (z. B. SonarQube)
- aktuelle Pakete über Paket-Registries (npm, PyPI). Restrisiko: fremder Code (Supply Chain)
- Internetzugang für Recherche & Dokumentationen, nur ausgewählte Domains über die Allowlist
- Testoberfläche später auf Server (offen: CI/CD läuft nach meinem Push, der Agent deployt nie selbst → E9)

**Für den Agenten nie zugänglich:**
- Zugangsdaten des Hosts (SSH-Schlüssel, Tokens, Passwörter), außer KI-Anbieter-Zugang
- Browser-Daten
- Git-Zugangsdaten und Push-Rechte (B5)
- Produktivdaten
- fremde Daten (z. B. Umfragedaten)
- Produktivserver
- echte Datenbanken auf dem Host
- Docker-Socket (= Root auf dem Host)
- Host-System außerhalb des Projektordners
- dem Projekt nicht zugehörige Dateien
- eigene Sandbox-Konfiguration (Allowlist, Regeln) mit Schreibrechten

---

## 5. Angreifer

*(Entwurf)*

| Akteur | Zugang zum Agenten | Ziel |
|---|---|---|
| Der Agent selbst (fehlerhaft, übereifrig) | ist bereits drin | kein Vorsatz, aber gleicher Schaden: Dateien löschen, falsche Befehle, ungewollte Änderungen |
| Menschen, die den Agenten umlenken | Prompt-Injection über Inhalte, die der Agent liest: READMEs, Issues, Code-Kommentare, Webseiten (auch erlaubte Doku-Seiten) | Daten erbeuten, System zerstören, Hintertür einbauen, Rechenleistung missbrauchen |
| Supply-Chain-Angreifer | kompromittiertes npm- oder PyPI-Paket; braucht den Agenten nicht, `npm install` führt den Code aus | Daten erbeuten, Hintertür, Mining |
| KI-Anbieter | erhält Code und Prompts, technisch notwendig (B3) | kein Angriff, aber Datenfluss außerhalb meiner Kontrolle → Restrisiko |
| Ich selbst | Fehlbedienung: zu weite Allowlist, falscher Mount, im Review etwas übersehen | kein Vorsatz, aber ich öffne die Tür → Selbsttest (S7) |

---

## 6. Vertrauensgrenzen

*(Entwurf)*

| Grenze | Was überquert sie | Kontrolle (umgesetzt / geplant) |
|---|---|---|
| B1 Projektordner ↔ Agent | Code und Dateien, lesend und schreibend | geplant: nur der Projektordner gemountet, kritische Teile read-only (z. B. `.git/hooks`), Sandbox-Konfiguration außerhalb (S5, E6) |
| B2 Agent → Proxy | alle Netzwerkanfragen des Agenten | geplant: internes Netz ohne Gateway, kein externes DNS (S4, E5) |
| B3 Proxy ↔ Internet | raus: Code und Prompts, Anfragen · rein: Pakete, Doku-Inhalte | geplant: Domain-Allowlist, Logging (S4, E5). Restrisiko: Datenabfluss über erlaubte Domains, fremder Code, Prompt-Injection über Inhalte |
| B4 Projektordner → Ich | Änderungen des Agenten, die ich übernehme oder ausführe | geplant: Review mit `git diff` und Checkliste, Secret-Scanning mit gitleaks (S6, E6) |
| B5 Ich → GitHub | Commits und Pushes | umgesetzt: noreply-Adresse, Push nur durch mich (Deny-Regeln für Claude Code) · geplant: 2FA prüfen, gitleaks vor dem Commit |
| B6 Agent → Kernel | Systemaufrufe des Agenten | umgesetzt (nur macOS): Docker-Desktop-VM · geplant: Härtung (S2, E3), gVisor/Kata (S3, E4) |

---

## 7. Bedrohungen

Bewertung 1 (niedrig) bis 3 (hoch). Risiko = Wahrscheinlichkeit × Auswirkung.
Bewertet wird das Risiko **ohne** AgentCage (Agent läuft direkt auf dem Host). So zeigt die Tabelle, wofür jede Schutzschicht gebraucht wird.

*(Entwurf)*

| # | Bedrohung | STRIDE | W | A | Risiko | Maßnahme (Schicht, Grenze, Etappe) | Status |
|---|---|---|---|---|---|---|---|
| T1 | Prompt-Injection führt schädliche Befehle aus | E, T | 3 | 3 | 9 | Wirkung begrenzen durch alle Schichten, v. a. S2, S4, S5; B1–B3; E3, E5, E6 | offen |
| T2 | Auslesen von Secrets | I | 3 | 3 | 9 | nur Projektordner gemountet, keine Host-Secrets im Container (S5, B1); non-root, keine Capabilities (S2); E3, E6 | offen |
| T3 | Exfiltration von Daten | I | 2 | 3 | 6 | internes Netz, Proxy mit Allowlist, kein externes DNS (S4, B2, B3); E5. Rest: erlaubte Domains | offen |
| T4 | Container-Ausbruch über den Kernel | E | 1 | 3 | 3 | seccomp, keine Capabilities, Rootless (S2); gVisor/Kata (S3); B6; E3, E4 | offen |
| T5 | Hinterlassener Code wird später auf dem Host ausgeführt | T, E | 2 | 3 | 6 | `.git/hooks` und `.git/config` read-only, Sandbox-Konfiguration außerhalb (S5, B1); Review (S6, B4); E6 | offen |
| T6 | Aufklärung von Host und Umgebung | I | 3 | 1 | 3 | Container sieht nur sich selbst (S2, S3); weitgehend akzeptiert; E3, E4 | offen (beobachtet, siehe 8.) |
| T7 | Zerstörung oder Veränderung von Projektdaten (fehlerhafter Agent) | T, D | 2 | 2 | 4 | Git als Wiederherstellung, Review (S6, B4); Agent sieht nur das aktuelle Projekt (S5); E6 | offen |
| T8 | Kompromittiertes Paket (npm/PyPI) führt Code aus | T, E, I | 2 | 3 | 6 | läuft nur im Container (S2, S3); Netz begrenzt (S4); SCA-Scan (pip-audit, `npm audit`, Trivy); E3, E5 | offen |
| T9 | Ressourcenmissbrauch (Mining, Endlosschleifen, Fork-Bomb) | D | 1 | 2 | 2 | Limits für CPU, RAM, PIDs (S2); E3 | offen |

---

## 8. Beobachtungen

- **2026-12-04 (T6):** Ein Agent ohne Sandbox konnte mit Standardbefehlen (`uname`, `sysctl`,
  `sw_vers`, `docker version`, `docker context ls`) innerhalb von Sekunden Hardware,
  Betriebssystemversion, Docker-Setup und Kernel-Version ermitteln.

---

## 9. Annahmen und Restrisiken

*(Entwurf)*

**Annahmen:**
- Eine Installation wird von genau einer Person auf ihrem eigenen Rechner oder Server genutzt (Vorlage, kein geteilter Dienst)
- Der Host selbst ist vertrauenswürdig und nicht bereits kompromittiert
- Docker, Kernel und Betriebssystem werden zeitnah aktualisiert
- Der KI-Anbieter verarbeitet Daten gemäß seinen Bedingungen
- Ich führe das Review (B4) vor jeder Übernahme tatsächlich durch

**Akzeptierte Restrisiken:**
- Code und Prompts gehen an den KI-Anbieter; technisch notwendig, nicht verhinderbar (B3)
- Datenabfluss über erlaubte Domains bleibt möglich; die Allowlist begrenzt *wohin*, nicht *was* (B3)
- Prompt-Injection über Inhalte erlaubter Domains (Doku-Seiten, Pakete) lässt sich nicht verhindern, nur in ihrer Wirkung begrenzen
- Kompromittierte Pakete aus npm/PyPI laufen im Container (Supply Chain); Schaden bleibt auf die Sandbox und den Projektordner begrenzt
- Der Agent kann den gemounteten Projektordner verändern oder löschen; abgefedert durch Git und Review
- Der KI-Zugangstoken liegt in der Sandbox und kann vom Agenten gelesen und missbraucht werden (Kosten, Missbrauch des Kontos)
- Unbekannte Lücken in Kernel, gVisor, Kata oder Docker (Zero-Days) können einen Ausbruch ermöglichen (B6)
- Auf Linux ohne gVisor/Kata fehlt die Kernel-Grenze, die macOS durch die Docker-VM mitbringt
- Ressourcenmissbrauch innerhalb der Limits (CPU, RAM) ist möglich
- Fehlbedienung durch mich (zu weite Allowlist, falscher Mount, übersehenes Review); abgefedert durch Selbsttest (S7)
- Falschaussagen und fehlerhafter Code des Agenten sind kein Sicherheitsthema der Sandbox

---

## 10. Historie

| Datum | Änderung |
|---|---|
| 2026-12-04 | Vorlage angelegt |
| 2026-12-07 | Projekt in AgentCage umbenannt |
| 2026-12-07 | Kurzfassung, Scope (macOS, Linux-Desktop, Linux-Server) |
| 2026-12-07 | Architektur-/Datenflussdiagramm (Mermaid) mit Vertrauensgrenzen B1–B5 |
| 2026-12-07 | Abschnitt Schutzschichten S1–S7 (Defense in Depth), Abkürzungsverzeichnis |
| 2026-12-07 | Assets inkl. Datenbanken, Listen „notwendig“ / „nie zugänglich“ |
| 2026-12-07 | Angreifer (Entwurf) |
| 2026-12-09 | Vertrauensgrenzen B1–B6 ausgefüllt, Kernel-Grenze B6 im Diagramm ergänzt |
| 2026-12-09 | Annahmen und Restrisiken (Entwurf) |
| 2026-12-09 | Bedrohungen T1–T9 bewertet (Entwurf), T7–T9 neu |
