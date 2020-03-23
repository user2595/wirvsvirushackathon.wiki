Database
===

## Changing the database

After changing the database model inside the application (not mysql) run the following commands to apply the changes actually to the mysql-server:
```
php bin/console doctrine:migrations:diff
php bin/console doctrine:database:drop --force
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```
**Note:** This will remove all the entities in the database!



