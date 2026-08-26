# Repo-Struktur — Best Practices (Recherche)

Datum: 2026-08-22
Zweck: Input für das ADR, das die kanonische Struktur festlegt. Kein Skill, keine Umsetzung — nur Fundament.

---

## Gelesene Quellen

| Quelle | Was sie beiträgt | Link |
|---|---|---|
| Diátaxis | Doku nach **Nutzerbedürfnis** trennen: Tutorial, How-to, Reference, Explanation | https://diataxis.fr/ |
| Cookiecutter Data Science | Trennung nach **Lebenszyklus**: roh vs. abgeleitet, Exploration vs. Ergebnis | https://cookiecutter-data-science.drivendata.org/ |
| World Bank Project Template | **Namensregeln**: lowercase, Bindestrich, themenbasiert | https://worldbank.github.io/template/docs/folders-and-naming.html |
| Python Packaging Guide | `src/`-Layout: warum importierbarer Code getrennt liegt | https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/ |
| ADR (adr.github.io) | Entscheidungs-Log: eine Entscheidung pro Datei, nummeriert | https://adr.github.io/ |
| standard-readme | README mit **festen Abschnitten in fester Reihenfolge** — maschinell prüfbar | https://github.com/RichardLitt/standard-readme |

---

## Was alle Quellen teilen — drei Achsen

Jede gute Struktur trennt nach denselben drei Achsen. Nicht nach Thema.

**1. Herkunft: roh vs. abgeleitet.**
CCDS ist hier am striktesten: `data/raw` heißt wörtlich *"the original, immutable data dump"*. Roh-Input wird nie überschrieben. Abgeleitetes ist jederzeit neu erzeugbar und darf gelöscht werden.
→ Konsequenz: Wer Input und Output im selben Ordner hat, kann nie sicher aufräumen.

**2. Zweck: Code vs. Doku vs. Daten vs. Wegwerf.**
CCDS trennt `notebooks/` (Exploration, nummeriert, wegwerfbar) von `reports/` (*"Generated analysis as HTML, PDF, LaTeX"*, also das Ergebnis) von `references/` (*"Data dictionaries, manuals, and all other explanatory materials"*, also Input-Wissen).
→ Genau die drei Töpfe, die bei dir verschwimmen: Testlauf, Ergebnis, Research.

**3. Lebenszyklus: aktiv vs. stillgelegt.**
GitHub kennt "archived repository" = nur-lesend, sichtbar, nicht gelöscht. ADR kennt "superseded" — eine Entscheidung wird nie editiert, sondern durch eine neue ersetzt, die alte bleibt stehen.
→ Archivieren heißt: sichtbar lassen, aber als tot markieren. Nicht löschen, nicht verstecken.

---

## Der Entscheidbarkeits-Test

Aus Diátaxis' Kernidee abgeleitet: Die Doku-Struktur folgt dem **Bedürfnis**, nicht dem Thema — weil das Bedürfnis eindeutig entscheidbar ist, das Thema nicht.

Praktische Regel für deine Struktur:

> Für jede Datei muss **eine einzige Frage** genügen, um den Ordner zu bestimmen. Wenn man nachdenken muss, ist die Struktur falsch.

Beispiele:
- *"Hab ich das gefunden oder erzeugt?"* → `research/` oder `reports/`. Entscheidbar.
- *"Ist das wichtig?"* → nicht entscheidbar. Taugt nicht als Ordner.

Das ist auch die Regel, die dein Aufräum-Skill braucht. Er kann nur automatisieren, was entscheidbar ist.

---

## Namensregeln (World Bank, wörtlich)

- **Kleinbuchstaben.** Kein CamelCase.
- **Bindestrich statt Unterstrich** — außer wo verboten (Python-Modulnamen).
- **Themenbasiert und informativ**: `damage-assessment`, nicht `DamageAssessment`.

Ergänzung, die überall implizit gilt:
- Keine Leerzeichen. Keine Umlaute. Kein Leerzeichen am Ende.
- Datierte Dateien mit ISO-Datum vorn: `2026-08-22-titel.md`. Sortiert sich von selbst.
- CCDS für Explorationsdateien: **Nummer + Kürzel + Beschreibung**, z.B. `1.0-jqp-initial-data-exploration`. Reihenfolge sichtbar, Herkunft sichtbar.

**Abgleich mit deinem Ist-Zustand:** Deine Projektordner verletzen fast alle Regeln — Leerzeichen (`26 - Routing Lab`), Großbuchstaben, Leerzeichen am Ende (`06- Sopars al repla /`), uneinheitliche Prefixe (`99 - ARCHIVED -`, `99- ARCHIVED  -`, zwei Leerzeichen).

---

## Warum `src/` ein Sonderfall ist

Python Packaging Guide, sinngemäß: `src/`-Layout heißt, importierbarer Code liegt in einem eigenen Unterordner. Der Effekt: Der Code lässt sich **nur ausgeführt, wenn das Projekt installiert ist** — Import-Pfade sind dadurch eindeutig, aber auch fest verdrahtet.

Übersetzung für deinen Aufräumer: Code-Ordner sind **Struktur mit Semantik**. Eine Datei dort zu verschieben ändert Verhalten, nicht nur Ordnung.

→ Das ist die harte Begründung für deine Entscheidung Nr. 8 (`src/` nur bei grünen Tests anfassen). Best Practice deckt sie.

**Doku-Ordner sind aber nicht folgenlos.** Auch dort brechen beim Verschieben: relative Markdown-Links, eingebettete Bilder, `[[wiki-links]]` (deine Memory-Dateien benutzen die), und Pfad-Angaben in `CLAUDE.md` und `PLAN.md`.

Das ist doppelt kritisch, weil genau diese Links das Signal aus Entscheidung Nr. 9 liefern ("nicht verlinkt → verdächtig"). Verschiebt der Aufräumer eine Datei, ohne die Verweise darauf mitzuziehen, stuft er sie beim nächsten Lauf selbst als Müll ein.

**Harte Anforderung an den Skill:** Beim Verschieben werden eingehende Verweise mit umgeschrieben — oder es wird nicht verschoben.

---

## README und Entscheidungs-Log — die zwei prüfbaren Artefakte

**README (standard-readme):** Feste Abschnitte in **fester Reihenfolge**. Titel, Kurzbeschreibung, Install, Usage, Maintainers, License. Der Punkt ist nicht Schönheit — es ist maschinell prüfbar. Ein Aufräumer kann "fehlt Abschnitt X" melden, ohne zu raten.

**ADR (adr.github.io):** Eine Entscheidung pro Datei, nummeriert, mit Begründung und Konsequenzen. Die Sammlung heißt *decision log*. Wichtigste Regel: **Eine ADR wird nie editiert.** Ist sie überholt, schreibt man eine neue und markiert die alte als *superseded*.

→ Passt exakt zu deiner Regel "Entscheidungen werden benannt, nie ausdiskutiert" in `PLAN.md`.

---

## Vorschlag: kanonische Struktur

Kern — gilt für **jedes** Repo, egal ob Code, Research oder Fotos:

```
README.md              was ist das, wie starte ich es
CLAUDE.md              Regeln für Agenten
PLAN.md                Orientierung in 30 Sekunden
docs/
  adr/                 ADRs, nummeriert, unveraenderlich (Matt Pocock-Konvention)
research/              gefunden, nicht erzeugt. Unveraenderlich.
reports/               erzeugt. Ergebnisse, die bleiben sollen.
sessions/              Protokolle: was in einer Session passiert ist. ISO-datiert.
sandbox/               Testlaeufe, Agenten-Wegwerf. Getrackt, nicht gitignored.
archive/YYYY-MM-DD/    stillgelegt, Originalpfad bleibt erhalten
```

Optional, je nach Repo-Typ:

```
src/                   Code. Nur bei gruenen Tests anfassen.
data/raw/              Roh-Input, unveraenderlich
data/derived/          erzeugt, jederzeit wegwerfbar
assets/                Bilder, Video, Binaerdateien. Nie automatisch verschieben.
```

**Die eine Frage pro Ordner:**

| Ordner | Frage |
|---|---|
| `research/` | Hab ich das gefunden? |
| `reports/` | Hab ich das erzeugt und will es behalten? |
| `sessions/` | Ist das ein Protokoll dessen, was passiert ist? |
| `sandbox/` | War das ein Versuch? |
| `docs/` | Erklärt das, wie man das Projekt benutzt? |
| `archive/` | Ist das tot? |

`sandbox/` ist der wichtigste neue Ordner. Er ist die ehrliche Heimat für Claude-Output, der beim Arbeiten anfällt. Solange es keinen gibt, landet dieser Output in `docs/` und vermischt sich — genau dein Ausgangsproblem.

### `sessions/` — der Ordner, den der Entscheidbarkeits-Test erzwingt

Der Test oben zerlegt den ersten Entwurf dieser Struktur. Beispiel aus deinem eigenen Bestand:
`Klimpel/chats/2026-08-12_pds-inventur-einrichten-und-organisieren.md`

Das ist nicht gefunden (`research/`), nicht als Ergebnis gemeint (`reports/`), kein Versuch (`sandbox/`). Ohne eigenen Ordner ist die Datei nicht einsortierbar — und sie ist genau die Sorte Datei, die dein Ausgangsproblem beschreibt. Deshalb `sessions/`: Protokolle, ISO-datiert, nie automatisch archiviert.

### `sandbox/` muss getrackt sein — nicht gitignored

Naheliegend wäre, `sandbox/` per `.gitignore` auszuschließen. Das bricht zwei deiner Entscheidungen:

- **Nr. 6** war: nie löschen, immer nach `archive/`. Ungetrackte Dateien haben keine Historie. Da ist nichts zurückzuholen.
- **Nr. 10** war: ein Commit, Diff anschauen, ein Befehl macht rückgängig. Ungetrackter Inhalt taucht im Diff nicht auf und wird vom Rückgängigmachen nicht erfasst.

Und dein Ausgangsproblem war ja gerade, dass guter Output im Müllhaufen landet. Ist der Müllhaufen ungetrackt, ist ein falsch einsortierter Treffer endgültig weg.

**Entscheidung fürs ADR, zwei Möglichkeiten:**
- **A (empfohlen):** `sandbox/` ist getrackt. Der Aufräumer darf dort räumen, alles landet in `archive/`, alles ist im Diff sichtbar und rückholbar.
- **B:** `sandbox/` ist gitignored. Dann hat der Aufräumer dort **keine Befugnis** — er fasst den Ordner nicht an, weil das Sicherheitsnetz dort nicht greift.

---

## Archivierungs-Regel

Aus GitHub-Archivierung und ADR-*superseded* abgeleitet:

1. Verschieben, nie löschen.
2. Ziel: `archive/YYYY-MM-DD/<originalpfad>` — der Originalpfad bleibt im Archiv erhalten. Damit ist Rückgängigmachen mechanisch möglich.
3. Eine Zeile pro Verschiebung in `archive/README.md`: was, woher, warum.
4. Archiv wird nie wieder automatisch angefasst.

---

## Wo Best Practice **nichts** hergibt — du musst entscheiden

1. **"Nicht verlinkt → verdächtig" ist keine etablierte Praxis.** Keine der Quellen kennt so eine Regel. Sie ist deine Erfindung. Sie ist überprüfbar, aber nicht erprobt — und sie schlägt bei genau den Dateien fehl, die nirgends verlinkt sind und trotzdem wertvoll: Session-Mitschriften, Meeting-Notizen, Research-Rohtext.
   Vorschlag zur Absicherung: **Alter als zweites Signal.** Nicht verlinkt **und** älter als N Tage **und** nicht in `research/` → verdächtig.

2. **Diátaxis passt nur auf `docs/`, nicht auf dein Grundproblem.** Diátaxis sortiert Doku nach Leserbedürfnis. Dein Problem ist Lebenszyklus (Versuch vs. Ergebnis). Das ist eine andere Achse. Diátaxis anwenden, aber nur unterhalb von `docs/`.

3. **Ein Repo pro Projekt vs. Container-Ordner.** Deine `00- GitHub/`, `04 - Personal Website/`, `11 -Conductor/` sind Container: Ordner voller Projekte, teils selbst Repos. Die Monorepo-Praxis ist hier eindeutig — verschachtelte git-Repos werden vermieden; ein Container ist eine Bequemlichkeit im Dateisystem, kein Repo-Muster. Entscheide bewusst: Container behalten (dann muss der Aufräumer sie erkennen und meiden) oder auflösen.

---

## Nächster Schritt

ADR schreiben mit genau fünf Punkten:
1. Diese Ordnerstruktur ist kanonisch — inklusive `sessions/` und `sandbox/`.
2. Verhältnis zu `project-setup`: welcher Skill besitzt die Wahrheit.
3. Diese Namensregeln gelten.
4. **Harte Vorbedingung:** Enthält ein Unterordner ein `.git`, ist der Ordner ein Container. Kein `git init`, Abbruch.
5. **Harte Anforderung:** Beim Verschieben werden eingehende Verweise umgeschrieben — sonst wird nicht verschoben.

Erst danach den Aufräum-Skill bauen.
