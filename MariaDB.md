### 1. Useful commands and queries 
* Table config info
```sql
SHOW TABLE STATUS;
```

* Show DB collation and encoding info
```sql
SELECT * FROM INFORMATION_SCHEMA.SCHEMATA;
```

* Change DB collation and encoding info
```sql
ALTER DATABASE partsplanet CHARACTER SET = 'utf8mb4' COLLATE = 'utf8mb4_unicode_ci';
```

* Change Table Engine
```sql
ALTER TABLE table_name ENGINE=InnoDB;
```

* Show more details on error
```sql
SHOW ENGINE INNODB STATUS;
```

* Change Table Collation and Char encoding
```sql
alter table <some_table> convert to character set utf8mb4 collate utf8mb4_unicode_ci;
```

* Show global vars
```sql
SHOW GLOBAL VARIABLES LIKE '%';
```
