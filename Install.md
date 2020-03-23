# Installation

## Ubuntu
1. Install Composer and [Symfony](https://symfony.com)
    * Run ``sudo apt-get update && sudo apt-get install composer``
    * Then follow the linux installation details on [this](https://symfony.com/download) site. 
    * You should now have Symfony installed. If there are missing dependencies (read: something does not work) then you might be missing the following packages: php-mysql, php-xml. On Ubuntu install these via ``sudo apt-get install php-mysql php-xml``.

2. Install [mariadb](mariadb.org) (or any mysql distribution, but I have set it up to use mariadb).
    * Run `sudo apt-get install mariadb-server`.
    * Create a new user called `wirvsvirus` with password `wirvsvirus`:
        ```
            $ sudo -i
            # mysql  
            mariadb [(none)]> CREATE USER 'wirvsvirus'@'localhost' IDENTIFIED BY 'wirvsvirus';  
            mariadb [(none)]> GRANT ALL PRIVILEGES ON *.* TO 'wirvsvirus'@'localhost';
            mariadb [(none)]> exit;
            # /etc/init.d/mysql start
            # exit;
        ```
        _IMPORTANT:_ You need to run MariaDB as a root/admin user for this to work.
        _Note:_ $, # and mariadb [(none)]> are just the prompts and not part of the actual command.
3. Go into the folder where you want to have the project and run ``git clone https://github.com/user2595/wirvsvirushackathon.git``
    * this creates a new folder called `wirvsvirushackathon` which contains the project.
4. cd into the new folder and checkout to the `dev` branch.
    ```
    $ cd wirvsvirushackathon
    $ git checkout dev
    ```
5. run the following commands to install dependencies and create the database with all tables:
    ```
    $ composer install
    $ php bin/console doctrine:database:create
    $ php bin/console make:migration`
    $ php bin/console doctrine:migrations:migrate`
    ```
9. Pray that the previous steps worked.
10. run `symfony server:start` and follow the link that will be printed to the command-line.
