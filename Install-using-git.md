This document is a step by step installation howto using a Git clone.

This document should work for any Linux / UNIX based system with Apache / MySQL / PHP5.

## Details

Get the Source

Log into the server where you wish to install ViMbAdmin.

Move to the directory where you wish to store the source. Note that it should not be checked out into any web exposed directory (e.g. do not checkout to `/var/www`). In my case, I'm going to use `/usr/local/vimbadmin` so I:

    cd /usr/local
    git clone git://github.com/opensolutions/ViMbAdmin.git

## Install Third Party Libraries

## Set Up and Create the Database

Log into your MySQL (or other) database and create a new user and database:

    mysql> CREATE DATABASE `vimbadmin`;
    mysql> GRANT ALL ON `vimbadmin`.* TO `vimbadmin`@`127.0.0.1` IDENTIFIED BY 'password';
    mysql> FLUSH PRIVILEGES;

Change the host as appropriate above and chose a secure random password.

We need to edit `ViMbAdmin/application/config/application.ini`` and set the Doctrine DSN string.

First copy the dist version to the real version:

    cp ViMbAdmin/application/configs/application.ini.dist ViMbAdmin/application/configs/application.ini

Using the above example, we'd set the following:

    resources.doctrine.connection_string = "mysql://vimbadmin:password@127.0.0.1/vimbadmin"

Now, move into the bin directory: `cd ViMbAdmin/bin` and execute:

    ./doctrine-cli.php create-tables

Your database is now ready.

## Configure the System

Now edit `ViMbAdmin/application/config/application.ini` and configure all parameters in the `[user]` section (except `securitysalt` - it's easier to do that later).

## Filesystem Parmissions

The web server user will need write access to `ViMbAdmin/var/`. On Debian / Ubuntu this is `www-data` but change as appropriate for your system:

    chown -R www-data: ViMbAdmin/var

## Set Up Apache

You need to tell Apache where to find ViMbAdmin and what URL it should be served under. In this example, we're going to serve it from `/vimbadmin` (e.g. `www.example.com/vimbadmin`). As such, we create an Apache configuration block as follows on our web server:

    Alias /vimbadmin /usr/local/vimbadmin/public
    
    <Directory /usr/local/vimbadmin/public>
        Options FollowSymLinks
        AllowOverride None
        Order allow,deny
        allow from all
    
        SetEnv APPLICATION_ENV production
    
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} -s [OR]
        RewriteCond %{REQUEST_FILENAME} -l [OR]
        RewriteCond %{REQUEST_FILENAME} -d
        RewriteRule ^.*$ - [NC,L]
        RewriteRule ^.*$ /vimbadmin/index.php [NC,L]
    </Directory>

You may need to edit the above if you're using a different URL or file system path. Reload Apache and you can now browse to your new installation.

## Welcome to Your New ViMbAdmin Installation!

You should now be greeted with a page welcoming you. If you didn't set the security salt above, then the installer will provide a random string. Place this in `ViMbAdmin/application/config/application.ini` before continuing. If you did set it, then enter it in the Security Salt input box.

This is a security step to ensure that only the person performing the installation can create a super administrator.

Now enter a username (which must be an email address) and a password.

Once you click save, you're done! Log in and work away.

## Next Steps

The next step is configuring a fully fledged mail system (Postfix, Dovecot for example) to use the above.

We'll write up an howto for this in time. Meanwhile, there are a number of howto documents for Postfix Admin which you can use.
