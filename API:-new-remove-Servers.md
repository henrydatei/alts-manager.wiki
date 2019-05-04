Mit diesen Funktionen kannst du Server hinzufügen und entfernen. Achte bitte darauf, dass diese Funktionen nicht über `http://deine-domain.de/alts/api` ansprechbar sind, sondern über `http://deine-domain.de/alts/newServer` bzw. `http://deine-domain.de/alts/removeServer`.

### Parameter für `newServer`
**server**: Der Name des Servers, der hinzugefügt werden soll. Bitte beachte, dass neue Server immer ans Ende der Tabelle kommen

### Parameter für `removeServer`
**serverweg**: Der Name des Servers, der gelöscht werden soll. Bitte beachte, dass der Server genau so geschrieben werden muss, wie er in der Tabelle `alts` geschrieben ist.

### Beispiele
```bash
curl "http://deine-domain.de/alts/newServer/newserver.php?server=TestServer1"
```
Fügt den Server `TestServer1` hinzu.

```bash
curl "http://deine-domain.de/alts/removeServer/removeserver.php?serverweg=TestServer1"
```
Löscht den Server `TestServer1`.