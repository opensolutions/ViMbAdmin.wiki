## Help Us!


We'd love for people to try these and provide feedback for different operating systems. Please let us know how you get on via our Google Group discussion list (vimbadmin-discuss at googlegroups dot com) or directly to the developers via vimbadmin _at_ opensolutions _dot_ ie.

## Get The Latest Version

Please visit:

http://code.google.com/p/vimbadmin/downloads/list

and download the latest version.

## Unpack to Your Target Directory

I'm going to use /usr/local/vimbadmin so I can proceed as follows assuming that I have downloaded the tar.bz version to my current working directory:

tar jxvf vimbadmin-0.1.tar.bz --directory /usr/local/
If using the tar.gz version, change the command line to:

tar zxvf vimbadmin-0.1.tar.bz --directory /usr/local/
Now create a symlink:

ln -s /usr/local/vimbadmin-0.1 /usr/local/vimbadmin
Thirdparty Libraries
ViMbAdmin requires the following third party libraries which are included with the svn checkout as external sources:

Zend Framework (V1.11 but other versions may work)
Doctrine (V1.2)
Smarty (V3 but later versions of 2 may also work)
These are checked out into the vimbadmin/library directory with the svn chackout. The following should help set them up for the packaged version:

Zend Framework
So long as Zend/Application.php is in your path, you should not need to do anything.

This should be the case with a package manager based install of Zend Framework. If not, then you can symlink the Zend directory to the ViMbAdmin library. For example, on Ubuntu 10.10:

ln -s /usr/share/php/libzend-framework-php/Zend /usr/local/vimbadmin/library/Zend
Doctrine
So long as Doctrine.php is in your path, you should not need to do anything.

If not, then you can symlink the parent directory containing Doctrine.php to the ViMbAdmin library. For example:

ln -s /path/to/doctrine/installation /usr/local/vimbadmin/library/Doctrine
Smarty
Again, ensure Smarty.class.php is in your path.

If not, then you can symlink the parent directory containing this file to the ViMbAdmin library. For example, on Ubuntu 10.10 you could:

ln -s /usr/share/php/smarty /usr/local/vimbadmin/library/Smarty
If you don't use the symlink method, you will need to update your vimbadmin/application/config/application.ini as follows (using the above Ubuntu 10.10 example):

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
; Smarty View
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
...
resources.smarty.plugins[] = APPLICATION_PATH "/../library/ViMbAdmin/Smarty/functions"
resources.smarty.plugins[] = "/usr/share/php/smarty/plugins"
resources.smarty.plugins[] = "/usr/share/php/smarty/sysplugins"
Next Steps
Please continue from the Set Up and Create the Database section of InstallUsingSubversion.