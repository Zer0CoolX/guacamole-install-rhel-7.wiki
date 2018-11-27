When using the LDAP extension for LDAP authentication its possible to also configure Apache Guacamole to use LDAPS, LDAP over SSL, for authentication. This requires that the AD and/or LDAP server is configured for this role and has a valid certificate for this purpose.

The article [here](https://blogs.msdn.microsoft.com/microsoftrservertigerteam/2017/04/10/step-by-step-guide-to-setup-ldaps-on-windows-server/) describes configuring Windows Server 2012 R2 (as well as 2008, 2012 and 2016) to utilize LDAPS for clients. It may be possible to have other servers, like a Linux based LDAP server, also utilize LDAPS. It is assumed in this documentation if you are aiming to use LDAPS that you know how to configure it server side and already have LDAPS functional in your domain.

For my purposes and in testing I have exported a .cer certificate file from my AD server according to the directions in the above linked article. I selected "Base-64 encoded X.509 (.CER)" as the format to export as. Its possible other formats may work but are untested by me.

To setup LDAPS using this Apache Guacamole installation script, you will need to download a copy of the exported certificate to the server we will install guacamole on (similar to how we would install a custom Guacamole extension). Make note of the certificate file name and location on the Guacamole server to which the cert was downloaded/copied to.

The prompts to use LDAPS are as follows (presumes "yes" selected for "Do you wish to install Guacamole's LDAP Extension?"):
1. **Use LDAPS instead of LDAP (Requires having the cert from the server copied locally, default: no):** | This is yes/no. If no is selected LDAP will be used and no certificate is required.

If "yes" selected from above:

2. **Enter the LDAP Port (default 636):** | The default LDAPS port is 636. Pressing enter (blank) or entering 636 will use the default port. If you have changed the LDAPS port server side you may use a custom port value.
3. **Enter a valid filename of the .cer certificate file (Ex: mycert.cer):** | This is the file name of the certificate file with extension .cer that was exported from the AD/LDAP server and copied locally to the server the Guacamole installation script is being run on.
4. **Enter the full path of the dir containing the .cer certificate file (must end with / Ex: /home/me/):** | This is the full path to the above certificate file ending in a slash. The file name from 3 and this path combine to make what should be a valid full path and file name to the certificate file.
5. **Enter the cacerts keystore password (default changeit):** | This is the password to the CA Certs keystore in JKS. The default is "changeit".

The above will accomplish two basic tasks "behind the scenes". First, it will add the `ldap-encryption-method: ssl` line to the `guacamole.properties` file. Secondly, it will run the `keytool -importcert` command to import the certificate specified into the cacerts keystore. Together, when configured properly, this should allow Apache Guacamole to authenticate using LDAPS.

Note: The material on [LDAP Authentication](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/LDAP-Authentication) is still valid and should be read and followed along with the above.