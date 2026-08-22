# Repo Organiser — Grilling-Ergebnis

Datum: 2026-08-22
Gegenstand: neuer Aufräum-Skill für `~/Projects`

---

## Entschieden

| # | Frage | Entscheidung |
|---|---|---|
| 1 | Skill oder Workflow/Cron? | **Skill.** Ein Repo, auf Zuruf, am Sessionende. Kein Cron, kein Multi-Repo-Workflow. |
| 2 | Melden oder anfassen? | **Anfassen und aufräumen.** |
| 3 | Größte Angst | Reibung. Wenn Till jedes Mal durchklicken muss, benutzt er es nie. |
| 4 | Scheitern sieht so aus | Er traut dem Ergebnis nicht und kontrolliert doch alles nach. |
| 5 | Woher kommt die Struktur? | **Feste Regel im Skill**, nicht pro Repo konfigurierbar. |
| 6 | Was passiert mit Müll? | **Nach `archive/` schieben.** Nie löschen. |
| 7 | Geltungsbereich | **Ganzes Repo**, auch `src/`, auch Assets. |
| 8 | Schutz für `src/` | Verschieben nur, wenn danach Build/Tests **grün** sind. Keine Tests da → nicht anfassen. |
| 9 | Müll-Erkennung | **Hartes Signal:** nicht verlinkt und nicht im Code benutzt → verdächtig. Kein Inhalts-Rateverfahren. |
| 10 | Kontrollpunkt | **Danach.** Alles in *einem* Commit auf eigenem Branch. Diff anschauen optional, ein Befehl macht rückgängig. |
| 11 | Ordner ohne git | Skill macht **selbst `git init` + ersten Commit**, bevor er aufräumt. |
| 12 | Asset-Ordner | Ordner mit vielen gleichartigen Dateien = Asset-Ordner, **bleibt unangetastet**. |
| 13 | Verhältnis zu `project-setup` | **Eigene Struktur** im Aufräumer. `project-setup` wird später angeglichen. |

---

## Was diese Antworten wirklich bedeuten

**Punkt 7 + 8 zusammen ergeben in der Praxis: report-only für Code.**
Die meisten der 63 Ordner haben keine Tests. Ohne grüne Tests fasst der Skill `src/` nicht an. Er meldet dann nur. Das ist genau die Option, die in Branch 1 verworfen wurde — sie kommt durch die Hintertür zurück. Kein Fehler, aber bewusst so hinnehmen.

**Punkt 10 + 11 sind Ausnahmen von den globalen Regeln in `~/.claude/CLAUDE.md`.**
Dort steht: vor Commit erst fragen; kein `git init` ohne Rückfrage. Der Aufräumer darf beides ohne Rückfrage. Das ist eine bewusste Ausnahme und muss im Skill so dokumentiert stehen, sonst kollidiert er später mit den globalen Regeln.

---

## Harte Vorbedingungen, die noch keine Antwort abdeckt

**A. Container-Ordner erkennen — sonst zerlegt Punkt 11 was.**
In der Liste ohne git stehen `00- GitHub/`, `04 - Personal Website/`, `09-Discovery tools/`, `11 -Conductor/`, `18 - pi/`. Das sind keine Projekte, das sind Ordner *voller* Projekte — und einige der Kinder sind echte Repos. `04 - Personal Website/` hat sogar `worktrees/`.
Regel: **Enthält ein Unterordner ein `.git`? Dann ist es ein Container. Nicht initialisieren, abbrechen.**

**B. Reihenfolge bei `git init`: erst `.gitignore`, dann `add`, dann `commit`.**
Sonst landen `node_modules/` und `__pycache__/` im ersten Commit. Beides im Scan gefunden (`08-Greg & glop/`, `12 - claude-infrastructure/`, `26 - Routing Lab/`). Bei Fotoordnern dasselbe Problem mit großen Dateien.

---

## Offen

1. **Riskantestes offenes Ding: Punkt 13.** Zwei Struktur-Wahrheiten nebeneinander (`project-setup` und Aufräumer) driften auseinander. "Später angleichen" ohne Artefakt passiert nie. Nächster Schritt: **ein ADR**, das festhält, welche Struktur kanonisch ist — mit Datum.
2. **Die Struktur selbst ist noch nicht definiert.** Entschieden ist nur *dass* es eine feste gibt, nicht *welche*. Ordnernamen und Regeln fehlen komplett.
3. **Punkt 9 hat keinen definierten Suchraum.** Verlinkt von wo — nur innerhalb des Repos? Zählen `[[wiki-links]]`? Session-Mitschriften wie `Klimpel/chats/2026-08-12_...md` sind nie verlinkt und sind trotzdem genau der Output, der bleiben soll.

---

## Zahlen aus dem Scan

- `~/Projects`: 63 Ordner, davon 32 mit git, 31 ohne.
- Wiederkehrende Ordnernamen: `context/`, `docs/`, `src/`, `archive/`
- Bestehende Konvention: Prefix `99 - ARCHIVED - ...`
- Typischer Dreck: `untitled folder 2`, `node_modules/` im Repo, Leerzeichen am Ende von Ordnernamen
