Some administrators may want to force their users to either of POP3 or IMAP. For example:

* force low value / non-critical / high-volume users to POP3 to save disk space;
* force internal / high value customers to IMAP to ensure their mail remains on the server where it may be part of a corporate backup procedure.

The actual implementation of this is very much mail server dependent. I have implemented and tested on Dovecot 2 so far and would appreciate the equivalent documentation for other servers to add to this page.


## Implementing Access Restrictions on Dovecot 2

The access restrictions are implemented during user authentication with the SQL backend. A typical _ViMbAdmin_ authentication configuration would be:

  
    password_query = SELECT username as user, password as password FROM mailbox WHERE username = '%u' AND active = '1'

To add access restriction to this, add the following clause to the end of the above:

    AND ( access_restriction = 'BOTH' OR access_restriction = UPPER( '%Ls' ) )

You can also read [Dovecot's own documentation](http://wiki2.dovecot.org/Authentication/RestrictAccess).