This document is a step by step installation howto for **ViMbAdmin**.

This document should work for any Linux / UNIX based system with Apache / MySQL / PHP5.4.

When downloading and installing IXP Manager, you can download a tarball from the [download manager](https://github.com/opensolutions/ViMbAdmin/downloads) or you can clone directly from Github.

In this documentation, we will assume you choose to clone from Github.


# Requirements

The frontend of ViMbAdmin is a PHP application which requires:

* a Linux / BSD host (Windows may be possible but we have not developed or ran IXP Manager on this platform);
* a Doctrine2 DBAL compatible database (we develop and run on MySQL >5.3);
* Apache (this is the only web server we have developed and run on, sorry Nginx users);
* PHP 5.4 (NB: this code will not run on older versions. 5.4 is standard on current FreeBSD and Ubuntu);
* Memcached (optional but very very recommended)

In addition to this, there are a number of third party libraries required. Do not install them in advance - you'll be instructed to do this during the installation process and there are some scripts to make it easier.

The libraries required for the MVC architecture are:

* Model: [Doctrine ORM 2.3](http://www.doctrine-project.org/)
* View: [Smarty](http://www.smarty.net/) (V3 or later)
* Controller: [Zend Framework](http://framework.zend.com/) (>= V1.12; ZF2 will not work)

And these are augmented with:

* [Bootbox](http://bootboxjs.com/) - extends Bootstrap's model dialog;
* [Bootstrap-Zend-Framework](https://github.com/inex/Bootstrap-Zend-Framework) - styles Zend forms using Bootstrap;
* [OSS-Framework](https://github.com/opensolutions/OSS-Framework) - a library of useful extensions to ZF by [Open Solutions](http://www.opensolutions.ie/); 
* [Minify[(https://github.com/opensolutions/Minify) - a tool to make minimising and packing JS and CSS files into bundles easier (optional).


Then, we additionally use the following which are included in our Git source:

* Twitter [Bootstrap](http://twitter.github.com/bootstrap/)
* [jQuery](http://jquery.com/)
  * [jQuery UI](http://jqueryui.com/)
  * [DataTables](http://datatables.net/)
  * [ColorBox](http://www.jacklmoore.com/colorbox)
  * [Chosen](http://harvesthq.github.com/chosen/)
  * [Throbber.js](http://aino.github.com/throbber.js/)
  * and a few smaller libraries (which can be found under `public/js/`


# Cloning from Github

Log into the server where you wish to install **ViMbAdmin**.

Move to the directory where you wish to store the source. Note that it **should not** be checked out into any web exposed directory (e.g. do not checkout to `/var/www`). In my case, I'm going to use `/usr/local/vimbadmin` so I:

    cd /usr/local
    git clone https://github.com/opensolutions/ViMbAdmin.git vimbadmin

As it stands, there is only really one branch of interest:

* **master** - this reflects tagged stable releases as found in the `.tar.gz` downloads. Use this if you want a stable system.

We tend to follow the [GitHub flow](http://www.barryodonovan.com/index.php/2012/07/03/two-git-branching-models) so other branches are typically features or bugs in development. Make sure you have checked out the master branch:

    cd /usr/local/vimbadmin
    git checkout master

It is strongly advised that you use the master branch. Any code under active development will be merged into master when it is considered ready.

# Install Third Party Libraries

Some of the required libraries (especially Zend, Smarty and Doctrine) are often available as packages with Linux / BSD distributions. You are free to use these packaged versions and link to them from the `library/` directory. However, these may (and often are) updated out of step with ViMbAdmin - so, for maximum stability you are strongly advised to use out methods below.

All of the libraries bar one can be installed by executing the following commands:

    cd /usr/local/vimbadmin
    ./bin/library-init.sh

This will download and install all the required libraries under `library/`.

These libraries can be updated later using `bin/library-update.sh`.

Doctrine ORM 2.3 is installed using PHP PEAR:
    
    pear channel-discover pear.symfony.com
    pear channel-discover pear.doctrine-project.org
    pear install doctrine/DoctrineORM-2.3.0

I've found a quirk here which requires a symbolic link to be added. Find the Doctrine directory where the above was installed:

* for Ubuntu: `/usr/share/php/Doctrine`
* for FreeBSD: 1/usr/local/share/pear/Doctrine`

and then (using Ubuntu as an example):

    cd /usr/share/php/Doctrine
    ln -s ../Symfony


# Creating a Database

ViMbAdmin requires a MySQL (*) database. In this step we will just create the database and access details, in a later step we will use Doctrine to create the schema.

(*) Doctrine ORM uses a Database Abstraction Layer (DBAL) meaning that [any supported database](http://www.doctrine-project.org/projects/dbal.html) by Doctrine should work fine but we have used MySQL exclusively.


## Database and User Creation

Use whatever means you like to create a database and user for IXP Manager. For example:

    $ mysql -u root -p
    mysql> CREATE DATABASE `vimbadmin`;
    mysql> GRANT ALL ON `vimbadmin`.* TO `vimbadmin`@`127.0.0.1` IDENTIFIED BY 'password';
    mysql> FLUSH PRIVILEGES;


# Configuring ViMbAdmin

This is probably the most crucial and involved step.

You'll find a sample configuration file in `application/config` which you should now copy as follows:

    cp application/configs/application.ini.dist application/configs/application.ini

You now need to edit that file which is commented in detail. Get a cup of coffee first and make sure you read right through it!

# Setting up the Database

We now need to use Doctrine to set up the tables (schema).

## Setting the Application Environment

A lot of the tools in `bin/` make use of `bin/utils.inc` which reads the application environment (`APPLICATION_ENV`) from `public/.htaccess` and this environment should correspond to the section in `application/config/application.ini` that you wish to use (e.g. `production`, `development`, etc).

Even if you plan to set these details in an Apache virtual host configuration, create this `.htaccess` file anyway so `utils.inc` can read the intended environment:

    cp public/.htaccess.dist public/.htaccess

and then edit as appropriate.


## Creating the Schema

If everything is set up correctly, the following (assuming you are in the `bin/` directory) should created your database:

    ./doctrine2-cli.php orm:schema-tool:create
    ATTENTION: This operation should not be executed in a production environment.
    
    Creating database schema...
    Database schema created successfully!


# Creating an Administrative User

If everything has worked, loading your new ViMbAdmin installation in your browser should open a final steps installation page where you create an administrative user. Just follow the instructions. If it does not appear automatically, goto `http://yourserver/install-apth/auth/setup`.

