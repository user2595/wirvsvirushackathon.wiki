## Symfony wont run
You might be missing php7. I think it already comes with composer but you never know.  
Also you might be missing some other php dependencies. Usually they are called
`php-$whatever_is_not_working$`.

**NOTE:** when I first installed Symfony `php-xml` and `php-mysql` were missing.

## Can't connect to mysql-driver
Install `php-mysql`.

## Merge conflict in .lock file
Delete it and run `composer install`.  
This only works in early days of development and might break the codebase later!



