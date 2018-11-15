Using this extension will allow, when correctly configured, signing into Guacamole using AD credentials. The LDAP menu will prompt for all the information required for LDAP to work properly in most cases. Primarily, this is done by using LDAP in conjunction with the MariaDB based authentication detailed in the official documentation [here](https://guacamole.apache.org/doc/gug/ldap-auth.html) under the heading "Associating LDAP with a database".

This essentially leads to a configuration in which LDAP is used to store/verify the credentials but user meta data is stored within the database, not LDAP. In other words things like the permissions a user has within Guacamole, what machines they are assigned, etc. are stored in the database not LDAP. This means that LDAP on the server side does not need to be altered for Guacamole to be able to use it for authentication.

### Important Manual Step(s)
After the script runs, and presuming everything was set properly, you will be able to login using the default Guacamole admin user (from the database) or any AD account (via LDAP) that is within the base OU provided during the prompts from the script.

However, you will need to use the local database account to initially grant at least one AD user admin permissions within Guacamole. After that it is possible (and advisable) to disable or delete the default admin account and use AD accounts for admin and standard usage going forward. AD accounts granted admin rights can grant other AD users admin rights as well, but no AD account will have admin rights by default, even if they are an admin within AD (remember, only the credentials/authentication are stored in LDAP, everything else is stored in the database).

To make an initial AD user an "admin", login using the default Guacamole user credentials (provided when the script completes) and do the following:

1. Go to "Settings". Click your user name at the top right of the screen, then "Settings" from the drop down.
2. Click the "Users" tab at the top of the screen.
3. Click the "New User" button towards the top left of the screen.
4. Fill in the username. This should be identical to the user name in AD.
5. Under the "Permissions" header, check off every box.
6. Click the "Save" button at the bottom of the page.

This AD account can now be used to administer Guacamole. If you login to Guacamole as this user now, the "Users" list from step 2 above will display the full list of AD users available based on the parameters entered during the script. You can grant other users admin abilities by simply selecting them from the user list (no need to create a new user, that's a 1 time process).

Keep in mind that the CN provided during the script needs to be an AD user with privileges to access and read from AD itself. Its advisable to create an AD account just for this purpose with a secure password.

The script does not currently account for LDAPS (encrypted LDAP), though Guacamole is capable of it. Doing so will require some minor changes to `guacamole.properties` and placing the required certificate on the Guacamole server.