# TodoApp
Einfache Aufgabenverwaltung für die SE-Übung.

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