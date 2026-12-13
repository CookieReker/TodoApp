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

### Szenario 6: Einen Merge-Konflikt lösen

**Wann entsteht ein Merge-Konflikt?**
Wenn auf zwei Branches dieselben Zeilen derselben Datei unterschiedlich geändert wurden (oder eine Datei auf einem Branch geändert und auf dem anderen gelöscht wurde). Git kann dann nicht automatisch entscheiden, welche Version gelten soll. In diesem Szenario wurde die Überschrift der README.md auf `main` und auf `feature-layout` verschieden geändert.

**Wie kennzeichnet Git widersprüchliche Änderungen?**
Git schreibt Konfliktmarker direkt in die Datei:
- `<<<<<<< HEAD` leitet die Version des aktuellen Branches ein,
- `=======` trennt die beiden Versionen,
- `>>>>>>> feature-layout` beendet die Version des zu mergenden Branches.

Außerdem zeigt `git status` die betroffene Datei als „both modified“ an, und die Eingabezeile zeigt `(main|MERGING)`.

**Wie kann ein Merge-Konflikt aufgelöst werden?**
1. Die Datei öffnen und den gewünschten Endstand herstellen (eine der Versionen behalten oder beide kombinieren).
2. Alle Konfliktmarker entfernen und die Datei speichern.
3. Die Datei mit `git add` als gelöst markieren.
4. Den Merge mit `git commit` abschließen.

Alternativ kann man den Merge mit `git merge --abort` abbrechen.

### Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

**Wie funktioniert `git revert`?**
`git revert <commit>` ermittelt die Änderungen des angegebenen Commits und wendet genau das Gegenteil davon als neuen Commit an: Hinzugefügte Zeilen werden entfernt, entfernte wieder hinzugefügt. Im Szenario wurde so die fehlerhafte Zeile in `todo.txt` wieder entfernt.

**Warum wird beim Revert ein neuer Commit erzeugt?**
Damit die bestehende Versionsgeschichte nicht verändert wird. Der fehlerhafte Commit bleibt erhalten, und es ist nachvollziehbar, dass und wann er rückgängig gemacht wurde. Das ist vor allem wichtig, wenn Commits bereits mit anderen geteilt (gepusht) wurden, da deren Historie sonst nicht mehr zur eigenen passen würde.

**Was ist der Unterschied zwischen `git revert` und `git reset`?**
- `git revert` fügt einen neuen Commit hinzu, der die Änderungen eines früheren Commits aufhebt. Die Historie bleibt vollständig erhalten, daher ist es auch für bereits geteilte Branches sicher.
- `git reset` setzt den Branch auf einen früheren Commit zurück; die späteren Commits verschwinden aus dem Branch (mit `--hard` gehen auch die Änderungen im Working Directory verloren). Damit wird die Historie umgeschrieben, deshalb sollte man `reset` nur für lokale, noch nicht gepushte Commits verwenden.

### Szenario 8: Änderungen vorübergehend sichern (Stashing)

**Wozu dient `git stash`?**
`git stash` sichert alle noch nicht committeten Änderungen (im Working Directory und in der Staging Area) in einem Zwischenspeicher und setzt das Working Directory auf den Stand des letzten Commits zurück. Später können die Änderungen wiederhergestellt werden, auch auf einem anderen Branch.

**Wann ist Stashing sinnvoll?**
Wenn man die aktuelle Arbeit kurz unterbrechen muss, sie aber noch nicht committen will, weil sie unfertig ist. Zum Beispiel, um schnell auf einen anderen Branch zu wechseln und dort einen dringenden Fehler zu beheben, oder bevor man mit `git pull` neue Änderungen holt.

**Was ist der Unterschied zwischen `git stash apply` und `git stash pop`?**
- `git stash apply` stellt die gesicherten Änderungen wieder her, behält den Eintrag aber in der Stash-Liste (z. B. um ihn noch auf einem anderen Branch anzuwenden).
- `git stash pop` stellt die Änderungen wieder her und entfernt den Eintrag anschließend aus der Liste. Tritt dabei ein Konflikt auf, bleibt der Eintrag erhalten.

### Szenario 9: Mit einem Remote-Repository arbeiten

**Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?**
Das lokale Repository liegt auf dem eigenen Rechner. Dort arbeitet und committet man, auch ohne Internetverbindung. Das Remote-Repository liegt auf einem Server (hier GitHub) und dient als gemeinsamer Austauschpunkt für das Team und als Sicherung. Beide sind unabhängig voneinander und werden nur über `git push`, `git fetch` und `git pull` abgeglichen.

**Worin unterscheiden sich `git fetch` und `git pull`?**
- `git fetch` lädt neue Commits vom Remote herunter und aktualisiert nur die Remote-Tracking-Branches (z. B. `origin/main`). Der eigene Branch und die Dateien bleiben unverändert, sodass man die Änderungen erst ansehen kann.
- `git pull` führt `git fetch` aus und integriert die Änderungen anschließend direkt in den aktuellen Branch (Merge).

Im Szenario war nach `git fetch` `origin/main` einen Commit vor dem lokalen `main`; erst `git pull` hat die Änderung übernommen.

**Was passiert bei `git push`?**
Die lokalen Commits, die auf dem Remote noch fehlen, werden hochgeladen, und der Branch auf dem Server wird auf den neuen Stand gesetzt. Enthält der Remote-Branch Commits, die lokal fehlen, lehnt Git den Push ab; man muss dann zuerst `git pull` ausführen.

### Szenario 10: Zusammenarbeit im Team (Pull Requests)

**Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
Alle arbeiten mit einem gemeinsamen Remote-Repository, das jeder lokal klont. Jeder entwickelt auf einem eigenen Feature-Branch, sodass sich die Arbeiten nicht gegenseitig stören. Die Branches werden gepusht und über Pull Requests in `main` integriert; mit `git fetch` bzw. `git pull` hält jeder seinen lokalen Stand aktuell. Im Szenario hat A auf `feature-deadlines` und B auf `feature-categories` gearbeitet.

**Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
Ein Pull Request ist eine Anfrage, einen Branch in einen anderen (meist `main`) zu übernehmen. Er ermöglicht ein Code Review durch andere Teammitglieder, Kommentare und Diskussionen zu einzelnen Änderungen sowie automatische Tests vor dem Merge. Außerdem dokumentiert er, was warum übernommen wurde.

**Warum sollte der Hauptbranch möglichst stabil bleiben?**
`main` ist die Basis, von der alle neuen Branches abzweigen, und meist der Stand, der ausgeliefert wird. Fehler in `main` betreffen das ganze Team und die Nutzer. Deshalb werden Änderungen nur geprüft über Pull Requests übernommen.