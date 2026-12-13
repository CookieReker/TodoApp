# TodoApp – Meine Aufgabenliste (Layout-Version)

Einfache Aufgabenverwaltung für die SE-Übung.

Prioritäten: [hoch], [mittel], [niedrig]

## Antworten zu den Fragen

### Szenario 1: Ein neues Projekt erstellen

**Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?**
- Working Directory: die Dateien, wie sie aktuell im Ordner liegen und bearbeitet werden.
- Staging Area: Zwischenbereich, in dem man mit `git add` festlegt, welche Änderungen in den nächsten Commit kommen.
- Repository: der `.git`-Ordner mit allen Commits, also der gespeicherten Versionsgeschichte.

**Warum müssen Dateien vor einem Commit mit `git add` vorgemerkt werden?**
So entscheidet man bewusst, welche Änderungen in den Commit kommen. Man kann auch nur einen Teil der Änderungen committen und so kleine, zusammengehörige Commits erstellen. Neue Dateien werden außerdem erst durch `git add` von Git verfolgt.

**Welche Informationen werden in einem Commit gespeichert?**
Ein Snapshot der Dateien, Autor (Name und E-Mail), Datum, die Commit-Nachricht, ein Verweis auf den Vorgänger-Commit und eine eindeutige ID (Hash).

### Szenario 2: Änderungen nachvollziehen

**Was zeigt `git diff` an?**
Die Änderungen im Working Directory, die noch nicht in der Staging Area sind. Hinzugefügte Zeilen sind mit `+` markiert, entfernte mit `-`.

**Worin unterscheiden sich `git diff` und `git diff --staged`?**
- `git diff`: vergleicht Working Directory mit der Staging Area (noch nicht vorgemerkte Änderungen).
- `git diff --staged`: vergleicht die Staging Area mit dem letzten Commit (das, was beim nächsten Commit übernommen wird).

Nach `git add` ist `git diff` deshalb leer, während `git diff --staged` die Änderungen zeigt.

**Warum sind aussagekräftige Commit-Nachrichten wichtig?**
Man erkennt in der Historie sofort, was und warum etwas geändert wurde, ohne den Code lesen zu müssen. Das hilft bei der Fehlersuche, beim Rückgängigmachen von Änderungen und anderen Teammitgliedern, das Projekt nachzuvollziehen.

### Szenario 3: Einen Fehler rückgängig machen

**Was ist der Unterschied zwischen `git restore` und `git restore --staged`?**
- `git restore <datei>`: setzt die Datei im Working Directory auf den Stand des letzten Commits (bzw. der Staging Area) zurück. Nicht gespeicherte Änderungen werden verworfen.
- `git restore --staged <datei>`: nimmt die Datei nur aus der Staging Area heraus, macht also `git add` rückgängig. Die Änderungen in der Datei selbst bleiben erhalten.

**Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?**
Bei `git restore <datei>` gehen alle Änderungen an dieser Datei verloren, die noch nicht committet (und nicht gestaged) wurden. Diese lassen sich nicht wiederherstellen, weil Git sie nie gespeichert hat. Bereits committete Stände und Änderungen an anderen Dateien bleiben unverändert.

### Szenario 4: Ein neues Feature entwickeln (Branching)

**Warum verwendet man Branches?**
Ein Branch ist eine eigene Entwicklungslinie. Man kann darauf an einem Feature oder Bugfix arbeiten, ohne den stabilen Stand auf `main` zu verändern.

**Was passiert mit den Dateien beim Wechsel zwischen Branches?**
Git ersetzt die Dateien im Working Directory durch den Stand des letzten Commits auf dem Ziel-Branch. Auf `main` waren die Prioritäten daher nicht sichtbar, auf `feature-priorities` schon. Nicht committete Änderungen werden mitgenommen; würden sie mit dem Ziel-Branch kollidieren, verweigert Git den Wechsel.

**Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?**
- `main` bleibt stabil und funktionsfähig.
- Mehrere Features können parallel und unabhängig entwickelt werden.
- Unfertige oder misslungene Arbeit kann einfach verworfen werden.
- Änderungen können vor der Übernahme geprüft werden (Code Review, Tests).

### Szenario 5: Das neue Feature integrieren (Merge)

**Was passiert bei einem Merge?**
Die Änderungen eines Branches werden in den aktuellen Branch übernommen. Haben sich beide Branches seit der Abzweigung weiterentwickelt, erstellt Git einen Merge-Commit mit zwei Vorgängern.

**Was versteht man unter einem Fast-Forward-Merge?**
Hat der Ziel-Branch (`main`) seit der Abzweigung keine eigenen neuen Commits, muss nichts zusammengeführt werden. Git verschiebt den Zeiger von `main` einfach auf den letzten Commit des Feature-Branches. Es entsteht kein Merge-Commit und die Historie bleibt linear. So war es beim Merge von `feature-priorities`.

**Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**
Ein Branch ist nur ein Zeiger auf einen Commit. Nach dem Merge sind alle seine Commits Teil von `main` und bleiben erhalten; gelöscht wird nur der Name. `git branch -d` verhindert außerdem das Löschen von Branches, die noch nicht gemergt wurden.