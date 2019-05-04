Mit diesen Funktionen kannst du Accounts (keine Main-Accounts) hinzufügen und entfernen. Achte bitte darauf, dass diese Funktionen nicht über `http://deine-domain.de/alts/api` ansprechbar sind, sondern über `http://deine-domain.de/alts/newAlt` bzw. `http://deine-domain.de/alts/removeAlt.`

### Parameter für newServer

**LoginData**: Die Login-Daten des Accounts. Müssen in der Form `username:password` sein.
**neueralt**: Der Minecraft-Name des neuen Accounts.

### Parameter für removeServer

**altweg**: Der Minecraft-Name des Accounts, der gelöscht werden soll. Bitte beachte, dass der Name genau so geschrieben werden muss, wie er in der Tabelle `alts` geschrieben ist.

### Beispiele
```bash
curl "http://deine-domain.de/alts/newServer/newserver.php?neueralt=TestAccount&LoginData=email@gmailcom:password"
```
Fügt den Account `TestAccount` mit den Login-Mail `email@gmail.com` und dem Passwort `password` hinzu.

```bash
curl "http://deine-domain.de/alts/removeServer/removeserver.php?altweg=TestAccount"
```
Löscht den Account `TestAccount`.