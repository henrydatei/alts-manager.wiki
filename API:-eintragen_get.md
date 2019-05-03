Mit dieser Funktion kann man einen Bann eines Accounts für einen Server eintragen.

### Parameter
- **alt**: Der Namen des Accounts (keine Mail!)
- **server**: Der Server, auf dem der Account gebannt wurde. Rechtschreibung muss exakt mit der in der Tabelle `alts` übereinstimmen
- **dauer**: Das Enddatum des Banns in der Form `YYYY-MM-DD HH:MM:SS`
- **perma**: Ob der Account permanent gebannt wurde
- **anzahl**: Die Anzahl der Tage, bis der Account wieder entbannt wurde

Nur einer der Parameter **dauer**, **perma** und **anzahl** muss gesetzt werden. Werden mehrere gesetzt ist folgende Reihenfolge wichtig
1. **perma**
2. **dauer**
3. **anzahl**

### Beispiel
```bash
curl "http://deine-domain.de/alts/api/eintragen_get.php?alt=Alt1&server=GommeHD&perma=1"
```
Das trägt einen Bann für den Account `Alt1` auf dem Server `GommeHD` ein, der niemals endet.

```bash
curl "http://deine-domain.de/alts/api/eintragen_get.php?alt=Alt1&server=GommeHD&perma=1&anzahl=30"
```
Das trägt einen Bann für den Account `Alt1` auf dem Server `GommeHD` ein, der niemals endet. Der Parameter **anzahl** wird ignoriert, da der Parameter **perma** eine höhere Priorität hat.

```bash
curl "http://deine-domain.de/alts/api/eintragen_get.php?alt=Alt1&server=GommeHD&anzahl=30"
```
Das trägt einen Bann für den Account `Alt1` auf dem Server `GommeHD` ein, der in `30` Tagen endet.

```bash
curl "http://deine-domain.de/alts/api/eintragen_get.php?alt=Alt1&server=GommeHD&dauer=2020-12-31%2022:00:00"
```
Das trägt einen Bann für den Account `Alt1` auf dem Server `GommeHD` ein, der am `31.12.2020` um `22:00:00` Uhr endet. Beachte: Leerzeichen müssen durch `%20` ersetzt werden.