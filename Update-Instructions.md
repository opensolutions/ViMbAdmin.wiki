
## Set Up and Create the Database

Log into your MySQL (or other) database and create a new user and database:

    mysql> CREATE DATABASE `vimbadmin`;
    mysql> GRANT ALL ON `vimbadmin`.* TO `vimbadmin`@`127.0.0.1` IDENTIFIED BY 'password';
    mysql> FLUSH PRIVILEGES;

Change the host as appropriate above and chose a secure random password.

We need to edit `vimbadmin/application/configs/application.ini`` and set the Doctrine DSN string.

First copy the dist version to the real version:

    cp vimbadmin/application/configs/application.ini.dist vimbadmin/application/configs/application.ini

Using the above example, we'd set the following:

    resources.doctrine.connection_string = "mysql://vimbadmin:password@127.0.0.1/vimbadmin"

Now, move into the bin directory: `cd vimbadmin/bin` and execute:

    ./doctrine-cli.php create-tables
