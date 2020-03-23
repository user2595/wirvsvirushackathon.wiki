Troubleshooting
===
## You can't access the database
Follow the steps in the installation guide.

## Symfony wont run
You might be missing php7. I think it already comes with composer but you never know.  
Also you might be missing some other php dependencies. Usually they are called
`php-$whatever_is_not_working$`.

_NOTE:_ when I first installed Symfony `php-xml` and `php-mysql` were missing.

## Can't connect to mysql-driver
Install `php-mysql`

## Merge conflict in .lock file
Delete it and run `composer install`.  
This only works in early days of development and might break the codebase later!



