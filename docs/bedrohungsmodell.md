# Bedrohungsmodell: SecureAgents

Lebendes Dokument. Wird mit jeder Projekt-Etappe aktualisiert.

---

## 1. Kurzfassung

1.
2.
3.
4.
5.

---

## 2. Scope

| Einsatzort | Beschreibung | Im Scope |
|---|---|---|
| macOS mit Docker Desktop | | ja |
| Linux-Server | | später (E9) |

**Architektur / Datenflüsse:**

```
(Skizze)
```

---

## 3. Assets

| Asset | Ort (generisch) | Schutzziel (C/I/A) | Auswirkung bei Verlust |
|---|---|---|---|
| | | | |

**Für den Agenten notwendig:**
-

**Für den Agenten nie zugänglich:**
-

---

## 4. Angreifer

| Akteur | Zugang zum Agenten | Ziel |
|---|---|---|
| | | |

---

## 5. Vertrauensgrenzen

| Grenze | Was überquert sie | Kontrolle (umgesetzt / geplant) |
|---|---|---|
| | | |

---

## 6. Bedrohungen

Bewertung 1 (niedrig) bis 3 (hoch). Risiko = Wahrscheinlichkeit × Auswirkung.

| # | Bedrohung | STRIDE | W | A | Risiko | Maßnahme (Etappe) | Status |
|---|---|---|---|---|---|---|---|
| T1 | Prompt-Injection führt schädliche Befehle aus | | | | | | offen |
| T2 | Auslesen von Secrets | | | | | | offen |
| T3 | Exfiltration von Daten | | | | | | offen |
| T4 | Container-Ausbruch über den Kernel | | | | | | offen |
| T5 | Hinterlassener Code wird später auf dem Host ausgeführt | | | | | | offen |
| T6 | Aufklärung von Host und Umgebung | | | | | | offen |

---

## 7. Beobachtungen

- **2026-12-04 (T6):** Ein Agent ohne Sandbox konnte mit Standardbefehlen (`uname`, `sysctl`,
  `sw_vers`, `docker version`, `docker context ls`) innerhalb von Sekunden Hardware,
  Betriebssystemversion, Docker-Setup und Kernel-Version ermitteln.

---

## 8. Annahmen und Restrisiken

**Annahmen:**
-

**Akzeptierte Restrisiken:**
-

---

## 9. Historie

| Datum | Änderung |
|---|---|
| 2026-12-04 | Vorlage angelegt |
