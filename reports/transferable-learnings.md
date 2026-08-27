# Transferable Learnings — Project SCAFFOLD

Was dieses Projekt über Arbeit gelehrt hat, nicht was in diesem Projekt passiert ist.
Sessions stehen in `sessions/`. Hier steht nur, was in einem anderen Repo, nächstes Jahr,
für jemanden der nie dabei war, noch stimmt.

Kanonischer Ort: `~/Projects/13 - project-scaffold/reports/transferable-learnings.md`.
Andere Repos zeigen hierher und zitieren als `project-scaffold#N`. Sie kopieren nicht.

Nummern sind dauerhaft. Ein falscher Absatz wird korrigiert oder als überholt markiert — nie umnummeriert.

---

## §1 — Eine Entscheidung gilt dort, wo sie ausgeführt wird, nicht dort, wo sie dokumentiert ist

**Moment.** ADR 0001 legt seit dem 25.08.2026 die Ordnerstruktur für alle Repos unter `~/Projects` fest — angenommen, begründet, versioniert. Am 27.08.2026 stellte sich beim Nachprüfen heraus: die drei Skills, die das ADR durchsetzen sollten, lagen doppelt. Quelle in `~/Projects/13 - project-scaffold/skills/`, laufende Kopie in `~/.claude/skills/user/`. `diff -q` über beide Paare: `project-setup` 125 geänderte Zeilen, `project-resume` 90 — und die *installierte* Kopie war jeweils die neuere. Ein drittes Paar existierte gar nicht mehr. Das ADR war die ganze Zeit korrekt und hat nichts gesteuert.

**Übertragbar.** Wo eine Regel als Text und als ausführbare Kopie existiert, driften beide auseinander, und die ausführbare gewinnt still. Prüfbar ist nicht, ob die Entscheidung geschrieben steht, sondern ob die laufende Kopie sie enthält. Der Test ist mechanisch — Pfad A gegen Pfad B — und muss bei jeder Änderung an einer der beiden Seiten laufen. Ohne ihn misst man die eigene Doku statt das eigene System. Gilt für Agent-Skills genauso wie für Dotfiles, Terraform-Module, Linter-Configs und jede Vorlage, die zum Benutzen kopiert wird.

*Dies ist das Signal der Session vom 27.08.2026 — siehe `sessions/2026-08-27-adr-alignment.md`.*

---

## §2 — Etwas stilllegen heißt, jeden Zeiger darauf im selben Commit stillzulegen

**Moment.** `~/.claude/commands/project-handoff.md` rief `Skill: project-handoff` auf. Der einzige Skill dieses Namens lag in `_deprecated/` und hieß `SKILL.deprecated.md` — von der Laufzeit also nie geladen. Der Befehl zeigte ins Leere, vermutlich seit Wochen. Erschwerend: die Beschreibung des Befehls versprach ein `HANDOFF.md`, das die stillgelegte v2.1.0 nie geschrieben hat. Zwei Aussagen über dieselbe Funktion, beide falsch, keine davon hat je einen Fehler geworfen.

**Übertragbar.** Eine Indirektion — Befehl zeigt auf Skill, Alias auf Funktion, Route auf Handler — bricht beim Stilllegen leise, weil die Auflösung erst zur Laufzeit passiert und ein Fehlschlag oft wie "nichts passiert" aussieht. Ein halb zurückgezogenes Paar ist schlechter als ein ganz aktives: es sieht benutzbar aus. Wer die eine Hälfte verschiebt, muss die andere im selben Commit mitnehmen, sonst gibt es keinen Zeitpunkt, an dem das System stimmig war. Und Beschreibungen sind Zeiger: eine Beschreibung, die etwas verspricht, das die Implementierung nicht tut, ist derselbe Bruch, nur unsichtbarer.

---

## §3 — Eine Vorbedingung, die abbricht, muss *nach* dem Pfad geprüft werden, der sie erfüllen würde

**Moment.** Am 27.08.2026 wurde `project-handoff` neu geschrieben (v3.0.0) und direkt gegen das Repo laufen gelassen, das ihn erzeugt hat. Schritt 1 des frischen Entwurfs lautete: kein `PLAN.md` gefunden → abbrechen. Direkt darunter stand der Zweig für Altprojekte, die noch auf `context/PROJECT-TRACKER.md` laufen. Ein Altprojekt hat per Definition kein `PLAN.md`. Die Wache sperrte also exakt die Projekte aus, für die der Zweig darunter geschrieben worden war. Der Fehler war eine Stunde alt und wurde nur gefunden, weil der Skill sofort auf dem eigenen Repo lief — durch Lesen war er nicht aufgefallen.

**Übertragbar.** Zwei Dinge. Erstens: Reihenfolge von Wachen ist Logik, nicht Kosmetik. Wenn ein Abbruch prüft, ob Zustand X existiert, und weiter unten steht der Code, der X herstellt, ist die Reihenfolge falsch herum — und der Fehler trifft nur den Randfall, also fällt er im Normalbetrieb nie auf. Zweitens: der erste Lauf eines Werkzeugs gehört auf das Repo, das es erzeugt hat. Das ist der einzige Ort, an dem man den Randfall selbst ist. Ein Werkzeug, das nur an gesunden Fällen getestet wurde, ist an genau den Stellen ungetestet, an denen es gebraucht wird.

---

## §4 — Ein Agent darf beobachten, was gilt; entscheiden darf er nicht, was offen ist

**Moment.** ADR 0001 führte `project-handoff` in seiner Widerspruchstabelle mit dem Vermerk **"Klären."** — also ausdrücklich unentschieden. Beim Aufräumen wurde daraus in drei Dateien gleichzeitig eine Tatsache: `README.md` und `CLAUDE.md` bezeichneten den Skill als *retired*, die ADR-Zeile stand auf *"Geklärt 2026-08-27 … wird nicht mehr weiterentwickelt"*. Erkennbar wurde es an einem Widerspruch, nicht an der Behauptung selbst: die Kopfzeile von `CLAUDE.md` sprach weiter von drei Skills. Zurückgerollt auf den reinen Befund, Frage gestellt — und die Antwort des Menschen war das Gegenteil: nicht stilllegen, umschreiben.

**Übertragbar.** Ein ausdrücklich offener Punkt in einem Entscheidungsdokument ist eine Aufgabe für einen Menschen, keine Lücke, die Kontext füllt. Ein Agent, der sie füllt, tut das plausibel, konsistent und in mehreren Dateien gleichzeitig — was es schwerer zu bemerken macht, nicht leichter. Zwei praktische Folgerungen: eine Zeile in einem Entscheidungs-Log darf festhalten, *was beobachtet wurde* ("nicht installiert", "zeigt ins Leere"), nie *was daraus folgt*, solange das offen ist. Und der zuverlässigste Hinweis auf einen ungefragten Alleingang ist nicht die Behauptung selbst, sondern eine Datei in der Nähe, die noch das Alte sagt.

---

## §5 — Eine Anweisung ersetzt keine früher festgehaltene Entscheidung; irreversible Schritte brauchen den Abgleich

**Moment.** Auf "push everything to main" standen sechs unveröffentlichte Commits bereit. Das Repo ist **public**. Im Tracker stand seit dem 14.05.2026 zu `PHILOSOPHY.md`: *"Held local — not yet pushed to the remote"*, weil Pass 2 — die Stimme — beim Menschen liegt. Die Anweisung war eindeutig und hätte einen bewusst zurückgehaltenen Entwurf ins offene Netz geschoben. Vorher gefragt; Antwort: zurückhalten. Beide Entwürfe wurden aus der ungepushten Historie entfernt, bevor gepusht wurde.

**Übertragbar.** Eine Anweisung wird im Jetzt gegeben, eine festgehaltene Entscheidung im Damals — und die zweite ist meistens die überlegtere. Wo beide kollidieren *und* der Schritt nicht zurückzunehmen ist (veröffentlichen, senden, löschen, deployen), ist die Kollision selbst die Information, die der Mensch braucht; sie zu benennen kostet einen Satz, sie zu übergehen kostet die Entscheidung. Der Test ist eng gefasst und deshalb brauchbar: nur bei Unumkehrbarkeit, nur bei belegtem Widerspruch. Für alles andere gilt die Anweisung. Praktisch heißt das: vor jedem irreversiblen Schritt einmal prüfen, was das Projekt über genau diese Sache schon aufgeschrieben hat.

---

## §6 — Datenschutz per `.gitignore` bezahlt man mit dem Sicherheitsnetz (offen)

**Moment.** ADR 0001 §6 legt fest, dass Wegwerf-Output *getrackt* wird und nicht gitignored: ungetrackte Dateien haben keine Historie, tauchen im Diff nicht auf und werden von einem Rückgängigmachen nicht erfasst — "Sicherheit vor Sauberkeit". Am 27.08.2026 wurde genau das umgedreht: `PHILOSOPHY.md` und ein unveröffentlichter Essay-Entwurf wurden gitignored, um sie von einem öffentlichen Remote fernzuhalten. Die Historie bis zu diesem Tag liegt auf einem lokalen Branch. Ab jetzt sind Änderungen an beiden Dateien nicht mehr versioniert.

**Status: offen.** Ob der Tausch trägt, ist ungeprüft. Er hält genau so lange, wie sich niemand darauf verlässt, dass die Dateien versioniert sind — und die Datei, an der jetzt gearbeitet wird, ist eine davon. Belegt wäre es erst, wenn ein Bearbeitungszyklus an `PHILOSOPHY.md` ohne Verlust durch ist, oder falsifiziert beim ersten verlorenen Absatz. Die naheliegende Alternative — Repo privat stellen, alles tracken, später öffnen — wurde nicht getestet.

**Übertragbar, sobald belegt.** Falls es trägt: Sichtbarkeit und Versionierung sind zwei Achsen, und `.gitignore` verschiebt beide gleichzeitig, obwohl nur eine gemeint war. Das saubere Werkzeug für "privat" ist die Sichtbarkeit des Repos, nicht die Auswahl der getrackten Dateien. Solange das nicht belegt ist, ist §6 keine Empfehlung, sondern eine offene Rechnung.
