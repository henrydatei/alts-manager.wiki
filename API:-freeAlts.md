Diese Funktion gibt eine Liste der freien Accounts (ohne Main-Accounts), die auf einem speziellen Server nicht gebannt sind, in folgendem Format zurück:
```
username:password:name
```

### Parameter
**server**: erwartet den Namen des Servers. Muss genau so wie in der Tabelle alts geschrieben werden

### Beispiel
```bash
curl "http://deine-domain.de/alts/api/freeAlts.php?server=GommeHD"
```