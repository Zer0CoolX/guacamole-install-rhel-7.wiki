This page will document the capabilities of the guac-install.sh script. Some features are executed by default and others are optional and user selectable via the prompts presented in interactive mode.

**WARNING: It is highly recommended to test this script in a dev environment prior to using it in a production setting!**

## 1. Source of Installation
When initially run, the script will display information about the Stable version and git version of Apache Guacamole as well as the Distro name, Major version number and machine architecture. This is when we pick the source to install ALL Guacamole packages provided by Apache from.

**Stable Version:** this version is sourced directly from the Apache Guacamole website according to the version number set in the scripts `GUAC_STBL_VER`. This is a static version number that will need to be updated in the script prior to running by the user when new, stable versions become available.

**Git Version:** this version is pulled from the main branch of the Apache Guacamole Github repo. It may contain newer features not available in the "Stable" version. It, however, will not have been as vigorously tested and may contain bugs. May not be ideal for a production environment.

The prompt will read:
> Pick the desired source to install from (enter 'stable' or 'git', default is 'stable'):

To select the Stable Version, enter `stable`, `Stable` or simply press enter with it left blank. To select Git Version, enter any variation of `git` (IE: `GIT`, `Git`, `git`, etc.).

## 2. Installation Menu
The menu will display the source (Stable or Git) and version number of Apache Guacamole (ex: 0.9.14 or 1.0.0, etc.) The menu will also display the Distro name, major version number and CPU architecture. The user is then presented with a number of prompts. Some of these are always displayed, some are conditional based on prior responses.

In most cases hints are given or the default value listed when feasible. The following are the prompts, some of which may be truncated to save space on this page.

1. `Root password for MariaDB/MySQL` | This is the password assigned to the root user of the database software itself. This may be required in the future should you need to act upon any databases (manually or via scripts).
2. `Guacamole DB name (default guac_db)` | this is the name given to the database that will be used by guacamole. This should ideally be a name that stands out as being specifically for guacamole.
3. `Guacamole DB username (default guac_adm)` | This is the name of the user that will be created so that Guacamole can interact with the database.
4. `Guacamole DB password` | this is the password that Guacamole will use to access/manipulate the database.
5. `Java KeyStore password` | this is the password assigned to the Java KeyStore. This may be required if you need to work with the Java KeyStore for other purposes, like storing certificates.
6. `Java KeyStore key-size to use (default 4096)` | This is the key strength/size in bits that the KeyStore will use for encryption. This should be at least 2048 (in my opinion), but I have set and recommend the default of at least 4096. Note: I have not tested higher than 4096!

The above will always be shown. Next are prompts that will either display or skip conditional menus based on the entries selected.

7. `Do you wish to install the Proxy feature (Nginx)? (default yes)` | This determines if Nginx is installed or not. The vast majority of cases this should be selected. It is what enables shortening the base URL of Guacamole, configures HTTP and HTTPS access and more. This should only be skipped if you know what you are doing and will use an alternative solution configured manually. See the wiki page on [Nginix Configuration](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/Nginx-Configuration) for details.

If yes was selected:
* `Enter a valid hostname or public domain such as mydomain.com (default localhost)` | This will be the server_name used in the nginx configs and if it is a public domain will be the site used to access Guacamole. Typically for LAN usage with no outside/public facing domain localhost is what should be used. This will allow access to the server from the same network (LAN) using either the IP address or the hostname of the server. If the server will be internet facing, then this should be your registered public domain, like mydomain.com. In this case external (and internal) access would be granted via the domain, such as mydomain.com.
* `Enter the URI path, starting with / for example /guacamole` | This changes the portion of the URL for your Guacamole server after the hostname/IP/domain. This would be something like the `/guacamole/` in `http://myserver.com/guacamole/`. You could, for example, make it just `/`, like `http://myserver.com/`
* `Use a more secure Nginx SSL configuration? (default no)` | This decides if just the base Nginx config is used or a more secure configuration. See [here](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/Nginx-Configuration) for details on Nginix configs in this script.

If yes for the "more secure" config is selected:
* `Use Forward Secrecy & DHE?` | Determines if a dhparam.pem file will be generated for forward secrecy/DHE and the Nginix SSL config is updated to include the ssl_dhparam line.

If yes to DHE:
* `Enter the DHE key-size to use.` | Determines the key size used in generating the dhparam.pem file. This seems to be more intensive than generating other "key" type files. Higher key sizes will result in noticeably longer times for generation to complete. This shouldn't deter users from using secure key strengths like 2048 or 4096, but if you are just testing the script, lower values might be desirable.

8. `Do you use Let's Encrypt to create a Valid SSL Certificate?` | Determines if LetsEncrypt is used to generate a valid/trusted SSL cert or if a self-signed cert is used. LetsEncrypt certs require the box having a public IP and/or public domain name.

If yes is selected:
* `Enter a valid e-mail for let's encrypt certificate:` | The email address that will be used for generating the LetsEncrypt cert.
* ~~`Enter a valid domain for let's encrypt certificate (ex. gucamole.company.com)` | The domain used by the Guacamole server for access from the web.~~ Changed: 1/15/2019 Now part of the Nginx menu. Will delete this entry when I am positive the different prompts are not needed for sure.
* `Enter the Let's Encrypt key-size to use` | The key strength used for the LetsEncrypt SSL cert. I would recommend at least 2048 if not 4096.

If no was selected (for 8):
* `Enter the Self-Signed SSL key-size to use` | The key strength to use for the self signed cert. I would recommend at least 2048 if not 4096 but this is up to the user.

9. `Do you wish to install Guacamole's LDAP Extension?` | Determines if the LDAP extension is installed or not. This provides the ability to authenticate using AD credentials instead of Guacamole's user database. This presumes the AD/LDAP server is already setup and configured. See the wiki page [LDAP Authentication](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/LDAP-Authentication) for important details and post script steps to have LDAP function properly.

If yes is selected:

10. `Use LDAPS instead of LDAP (Requires having the cert from the server copied locally, default: no)` | Determines if LDAPS prompts will be presented and if Guacamole will use LDAPS instead of LDAP.

* `Enter the LDAP Port (default 389/636)` | This is the port LDAP uses to communicate. 389 is the default for standard LDAP. If using LDAPS (Secure LDAP via SSL) than the port is likely 636.

If yes for LDAPS:
* `Enter a valid filename of the .cer certificate file (Ex: mycert.cer)` | The locally accessible .cer certificate file exported from the LDAP/S server. See wiki page about LDAPS for more details.
* `Enter the full path of the dir containing the .cer certificate file (must end with / Ex: /home/me/)` | This is the local directory that the above mentioned .cer certificate file is within.
* `Set the password for the CACert Java Keystore (default: changeit)` | This changes the password for the cacert keystore in the Java Keystore. This is later used as the password for the cacert keystore to store the .cer certificate to which facilitates LDAPS.

If yes for LDAP or LDAPS
* `Enter the LDAP Server Hostname (use the FQDN, Ex: ldaphost.domain.com)` | This is the AD/LDAP server FQDN which is basically hostname + domain.
* `Enter the LDAP User-Base-DN (Ex: dc=domain,dc=com)` | This is essentially your domain in a special syntax. IE: `domain.com` becomes `dc=domain,dc=com`.
* `Enter the LDAP Search-Bind-DN (Ex: cn=user,ou=Admins,dc=doamin,dc=com)` | This is essentially a user account, its organization unit and domain in the same special syntax. This user should have the ability to read AD/LDAP and return other users. I generally create a special user for this purpose on the AD/LDAP server called something like "guac", "guac-user" or "guac-adm" with a strong password.
* `Enter the LDAP Search-Bind-Password:` | The password for the above account.
* `Enter the LDAP Username-Attribute (default sAMAccountName)` | Unless you have customized things heavily and know what you are doing, leave this alone/default.
* `Enter a custom LDAP user search filter (default objectCategory=*)` | This uses LDAP query syntax to filter the number of users that are listed within Guacamole and have access to guacamole from AD/LDAP. The default is basically a catch all and can include things like machines, groups, service accounts, etc. This option can be used to exclude users from being included in Guacamole. See the wiki page for LDAPS and only set this if you have a need to, have tested your query and know it will work.

11. `Do you wish to install a custom Guacamole extension from a local file? (default no)` | Determines if a custom extension stored locally on the server we are running the script on is to be installed or not. This may be something like the custom login page extension/template I have mentioned on the wiki page [Customizing the Apache Guacamole Login Screen](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/Customizing-the-Apache-Guacamole-Login-Screen).

If yes is selected:
* `Enter a valid filename of the .jar extension file (Ex: myextension.jar)` | This is the file name for the custom extension. It needs to be in a .jar format and is assumed to have been created and tested prior to running this script.
* `Enter the full path of the dir containing the .jar extension file (must end with / Ex: /home/me/)` | This is the path to the above file for the custom extension, locally on the server we are running the script on. The path must end with a slash. Together with the file name this combines to form the full filename and path. If it doesnt exist, the script will prompt for these again.

## Process
After answering the prompts, the script runs with basic/clean output describing the stages of the script. There are upto 2 points after this that the script requires human input. 

The process from completion of the menu prompts to the script finishing can take a while. The time will depend on the power of the server, internet speed and the options selected. It could range from a few minutes to roughly an hour or more.

1. Java KeyStore input. The wizard will ask for things like email address. If testing these can be left blank, otherwise be sure the information entered is known for future use when needed.
2. Self-signed SSL cert. If not using LetsEncrypt, you will be prompted for similar input for the self-signed SSL cert. If testing, leaving these blank will proceed. If using in production or long term its recommended to fill in with appropriate information known and usable for future needs.

## Completeion
When finished, a series of completion messages will be displayed in the terminal. This will provide information like the full path to the log file generated by the script, the URL of the Guacamole server and default credentials to login via the web client.

As per the warnings, I highly recommend immediately changing the default Guacamole user/password, disabling the account or deleting it. If using LDAP, be sure to make at least 1 AD account Guacamole admin as per the directions [here](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/LDAP-Authentication#important-manual-steps). If using just the database authentication, be sure to create another admin account prior to disabling/deleting the default.

While not required, rebooting the server after completion is a good idea as well. As the script runs an update, its possible the server may have installed newer kernel(s) and have made other major changes. This also ensures all services automatically start properly.

See the wiki for help should the script have failed or stopped prematurely. See the troubleshooting and known issues should the script complete but Guacamole is not functional.