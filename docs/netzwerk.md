# Netzwerk

## Aufbau
- Agent nur im Docker-Netz mit `internal: true`
- Proxy-Container in internem + externem Netz, einziger Weg nach außen
- Agent nutzt `HTTPS_PROXY` / `HTTP_PROXY`

## Allowlist

| Domain | Wofür | Risiko als Exfiltrationskanal |
|---|---|---|
| | | |

Bewusst **nicht** freigegeben:
-

## DNS
- Kein externes DNS aus dem Agent-Container (vgl. CVE-2024-29018)
- Namensauflösung nur durch den Proxy

## Logging
- Ort der Proxy-Logs:
- Beobachtete Domains eines echten Agent-Laufs:

## Restrisiken
- Exfiltration über erlaubte Domains
- Proxy-Ausfall → fail-closed (zu verifizieren)

## Entscheidung
- Gewählt (Proxy):
- Alternativen:
- Begründung:
