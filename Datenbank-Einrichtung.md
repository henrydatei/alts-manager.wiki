Die richtige Struktur der Datenbank ist essentiell. Wir empfehlen die Beispieldaten mit zu übernehmen, da wir nicht wissen was passiert, wenn man die Datenbanken leer lässt und auf die Webseite zugreift.

Das Projekt braucht genau eine Datenbank mit dem folgenden Tabellen:
- `accounts`: enthält E-Mail, Passwort und Namen des Accounts
- `main_accounts`: enthält Namen der Main-Accounts. 
- `alts`: speichert für jeden Account (auch Main-Accounts) und jeden Server den aktuellen Bann-Zustand
- `removed_alts`: ein Papierkorb für Accounts
- `histroy`: speichert alle Änderungen an der `alts`-Tabelle

### Die accounts-Datenbank
```sql
-- Erzeugen der Tabelle
CREATE TABLE `accounts` (
  `username` text NOT NULL,
  `password` text NOT NULL,
  `displayed_name` text NOT NULL,
  `id` int(2) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- Ein paar Beispiel-Accounts
INSERT INTO `accounts` (`username`, `password`, `displayed_name`, `id`) VALUES('test1@gmail.com', '123456', 'test-account1', 1);
INSERT INTO `accounts` (`username`, `password`, `displayed_name`, `id`) VALUES('test2@gmail.com', '123456', 'test-account2', 2);
INSERT INTO `accounts` (`username`, `password`, `displayed_name`, `id`) VALUES('test3@gmail.com', '123456', 'test-account3', 3);
INSERT INTO `accounts` (`username`, `password`, `displayed_name`, `id`) VALUES('test4@gmail.com', '123456', 'test-account4', 4);
INSERT INTO `accounts` (`username`, `password`, `displayed_name`, `id`) VALUES('test5@gmail.com', '123456', 'test-account5', 5);

-- Primary-Key
ALTER TABLE `accounts` ADD PRIMARY KEY (`id`);
ALTER TABLE `accounts` CHANGE `id` `id` INT(2) NOT NULL AUTO_INCREMENT;
```

### Die main_accounts-Datenbank
Die Spalte `only_friendlist` gibt an, ob dieser Account nicht auf der Hauptseite angezeigt werden soll, sondern nur in die Freundeslisten für den Hack-Client eingefügt werden soll.
```sql
-- Erzeugen der Tabelle
CREATE TABLE `main_accounts` (
  `id` int(11) NOT NULL,
  `username` varchar(50) NOT NULL,
  `only_friendlist` int(1) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- Ein paar Beispiel-Accounts
INSERT INTO `main_accounts` (`id`, `username`, `only_friendlist`) VALUES(1, 'Main1', 0);
INSERT INTO `main_accounts` (`id`, `username`, `only_friendlist`) VALUES(2, 'Main2', 0);
INSERT INTO `main_accounts` (`id`, `username`, `only_friendlist`) VALUES(3, 'Freund1', 1);
INSERT INTO `main_accounts` (`id`, `username`, `only_friendlist`) VALUES(4, 'Freund2', 1);

-- Primary-Key
ALTER TABLE `main_accounts` ADD PRIMARY KEY (`id`);
ALTER TABLE `main_accounts` CHANGE `id` `id` INT(11) NOT NULL AUTO_INCREMENT;
```

### Die alts-Datenbank
```sql
-- Erzeugen der Tabelle
CREATE TABLE `alts` (
  `Main1` text DEFAULT NULL,
  `Main2` text DEFAULT NULL,
  `test-account1` text DEFAULT NULL,
  `test-account2` text DEFAULT NULL,
  `test-account3` text DEFAULT NULL,
  `test-account4` text DEFAULT NULL,
  `test-account5` text DEFAULT NULL,
  `server` text NOT NULL,
  `id` int(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- Ein paar Beispiel-Accounts
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'UberMC', 11);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'GommeHD', 16);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'Rewinside', 17);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'Hypixel', 18);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'Shotbow', 19);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'Hive', 20);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'RandyMC', 25);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'CubeCraftGames', 27);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'MineSucht', 32);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'MC Brawl', 38);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'Twerion.net', 41);
INSERT INTO `alts` (`Main1`, `Main2`, `test-account1`, `test-account2`, `test-account3`, `test-account4`, `test-account5`, `server`, `id`) VALUES(NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'Mineplex', 43);

-- Primary-Key
ALTER TABLE `alts` ADD PRIMARY KEY (`id`), ADD UNIQUE KEY `id` (`id`);
ALTER TABLE `alts` CHANGE `id` `id` INT(10) NOT NULL AUTO_INCREMENT;
```

### Die removed_alts-Datenbank
```sql
-- Erzeugen der Tabelle
CREATE TABLE `removed_alts` (
  `id` int(4) NOT NULL,
  `username` text NOT NULL,
  `password` text NOT NULL,
  `displayed_name` text NOT NULL,
  `date` date NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- Beispiel-Einträge sind nicht notwendig

-- Primary-Key
ALTER TABLE `removed_alts` ADD PRIMARY KEY (`id`);
ALTER TABLE `removed_alts` CHANGE `id` `id` INT(4) NOT NULL AUTO_INCREMENT;
```

### Die history-Datenbank
```sql
-- Erzeugen der Tabelle
CREATE TABLE `history` (
  `id` int(10) NOT NULL,
  `datum` varchar(10) NOT NULL,
  `uhrzeit` varchar(8) NOT NULL,
  `ip` varchar(50) NOT NULL,
  `useragent` text DEFAULT NULL,
  `account` varchar(50) DEFAULT NULL,
  `action` varchar(50) NOT NULL,
  `alt` varchar(50) DEFAULT NULL COMMENT 'altaenderung, bannaenderung',
  `main` int(1) DEFAULT NULL COMMENT 'altaenderung',
  `bann_vorher` varchar(30) DEFAULT NULL COMMENT 'bannaenderung',
  `bann_nachher` varchar(30) DEFAULT NULL COMMENT 'bannaenderung',
  `server` varchar(50) DEFAULT NULL COMMENT 'serveraenderung'
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- Beispiel-Einträge sind nicht notwendig

-- Primary-Key
ALTER TABLE `history` ADD PRIMARY KEY (`id`);
ALTER TABLE `history` CHANGE `id` `id` INT(10) NOT NULL AUTO_INCREMENT;
```