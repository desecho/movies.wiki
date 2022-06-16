### Commands to create a DB user
```sql
CREATE USER 'movies'@'10.%' IDENTIFIED BY 'password';
GRANT ALL ON `movies`.`*` to 'movies'@'10.%';
FLUSH PRIVILEGES;
```