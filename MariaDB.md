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
ALTER DATABASE partsplanet CHARACTER SET = 'utf8' COLLATE = 'utf8_general_ci'
```