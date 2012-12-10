
System plugins have a few difference to non-system plugins: they can have specific schema for their use; files and templates are all bundled with the main code. 

This is an example of that were we rely on the `mailbox.access_restrictions` database column. 

See the [access permissions](Access-Permissions) page for details on what this plugin does.

This plugin comprises three files:

* `application/plugins/AccessPermissions.php`
* `library/ViMbAdmin/Form/Mailbox/AccessPermissions.php`
* `application/views/mailbox/form/access-permissions.phtml`

It is also disabled (if desired) and configured in `application.ini`:

    vimbadmin_plugins.AccessPermissions.disabled = false
      
    ; specify the options which should be allowed for access restrictions
    vimbadmin_plugins.AccessPermissions.type.SMTP = "SMTP"
    vimbadmin_plugins.AccessPermissions.type.IMAP = "IMAP"
    vimbadmin_plugins.AccessPermissions.type.POP3 = "POP3"


The functionality is all controlled via two hooks in `application/plugins/AccessPermissions.php`:

## `mailbox_add_formPostProcess()`

This adds the access permissions subform to the add / edit mailbox form.

All validation is encapsulated within the subform class.

## `mailbox_add_addPostvalidate`

This sets the database column appropriately.
