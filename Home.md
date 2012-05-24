# Welcome to ViMbAdmin

![ViMbAdmin Logo](https://github.com/opensolutions/ViMbAdmin/blob/develop/data/logo/logo_250x80.jpg?raw=true)

ViMbAdmin (pronounced vim-be-admin and meaning Virtual Mailbox Administration) is intended as an alternative to (and a near slot in replacement) for the popular but dated [Postfix Admin](http://postfixadmin.sourceforge.net/) application.

It has been developed by [Open Solutions](http://www.opensolutions.ie/), a company based in Dublin, Ireland specialising in PHP web application development, Linux and UNIX system administration and ISP grade networking and we are releasing it under a GPL V3 license. It is written in PHP using the [Zend Framework](http://framework.zend.com/), [Doctrine ORM](http://www.doctrine-project.org/) and [Smarty](http://www.smarty.net/) with [JQuery](http://www.jquery.com/) on the frontend.

If you find this software useful, please consider making a donation to our [chosen charity](http://www.opensolutions.ie/open-source/vimbadmin/donate).

## Live Demo and Screenshots

We run a live demo which resets every two hours at: http://www.opensolutions.ie/vimbadmin/

You can browse screenshots at: http://www.opensolutions.ie/open-source/vimbadmin/

## Documentation

* [Change Log](https://github.com/opensolutions/ViMbAdmin/blob/master/CHANGELOG)
* [Updating](https://github.com/opensolutions/ViMbAdmin/blob/master/UPDATING)
* Installation from packages: [[Installation Instructions]]
* Installation from Git: [[Install Using Git]]
* Migrate from Postfix Admin: [[Migrate From PostfixAdmin]]
* Migrate from Postfix Admin: [[Postfix and MySQL Integration]]

## Community and Discussion

We have a mailing list for discussion on Google Groups where the developers are also present:

* http://groups.google.com/group/vimbadmin-discuss

Latest news is posted at:

* http://www.opensolutions.ie/blog/category/vimbadmin/ ([RSS feed](http://www.opensolutions.ie/blog/category/vimbadmin/feed/))

## Requirements

* a mail server such as Postfix which supports virtual domains and mailboxes;
* a compatible IMAP/POP3 server (such as Dovecot and Courier)
* a Doctrine / PDO supported database (which includes MySQL, PostgreSQL, MS SQL Server, InterBase?, Firebird, SQLite;
* PHP v5;

## Features

Standard and enhanced features from Postfix Admin include:

* Super admin(s) user level with full access;
* Admin(s) user level with access only to assigned domains and their mailboxes and aliases;
* Super admins can create and modify super admins and admins;
* [JQuery Datatable](http://www.datatables.net/) throughout for quick in browser searching and pagination;
* Create, modify and purge domains including limited the number of mailboxes and aliases a non-super admin can create per-domain;
* Activate / deactivate admins, domains, mailboxes and aliases at the click of a button;
* Full logging;
* Facility for users (mailbox owners) to change their password;
* Unlike Postfix Admin, ViMbAdmin has a single login point for all administrators whether super or not.

Additional features include:

* Very configurable including:
  * set default values for quotas, number of mailboxes and aliases for domain creation;
  * added additional columns to the mailbox schema (including UID, GID, homedir and maildir);
  * templated welcome and settings email for users;
* many many many password schemes supported - see [[Password Schemes]];
* admin users table is secured with salted SHA passwords;
* Forgotten Password / Password Reset function for admins;

## Compatibility with Postfix Admin

We have for the most part stuck with Postfix Admin's database structure (domains, admins, domain admins, mailboxes and aliases) with small changes such as the addition of an integer primary key. Some simple SQL statements in the installation will quickly convert your existing database for use.

Almost all features (and some additions) are included with the exception of vacation support. All contributions are welcome.

## Additional Information and Feedback

Our development process has not ended on this but we have completed the majority of features we require. Please contact us if you would like to contribute to additional development (either by coding or enticing us with a donation to our chosen charity).

We will create (and we welcome) how to documents on setting up mail platforms using ViMbAdmin. For now, existing Postfix Admin how to documents will be compatible.

## Logo

The nerds at [Limeworks Australia](http://www.limeworks.com.au/) designed and contributed a super logo (see [this source directory](https://github.com/opensolutions/ViMbAdmin/tree/master/data/logo)) to the project which we now display with pride.

There are various sizes available which people can freely use so long as they link back to this project.