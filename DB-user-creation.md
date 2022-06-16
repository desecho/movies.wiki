### Commands to create a DB user
```sql
CREATE USER 'movies'@'movies' IDENTIFIED BY 'password';
GRANT ALL ON `movies`.`*` to 'movies'@'movies';
FLUSH PRIVILEGES;
```