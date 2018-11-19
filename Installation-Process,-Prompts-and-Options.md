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
* `Guacamole Server IP address or hostname (default localhost)` | This will be the hostname used in configurations.
* `Enter the URI path, starting with / for example /guacamole` | This changes the portion of the URL for your Guacamole server after the hostname/IP/domain. This would be something like the `/guacamole/` in `http://myserver.com/guacamole/`. You could, for example, make it just `/`, like `http://myserver.com/`
* `Use a more secure Nginx SSL configuration? (default no)` | This decides if just the base Nginx config is used or a more secure configuration. See [here](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/Nginx-Configuration) for details on Nginix configs in this script.

If yes for the "more secure" config is selected:
* `Use Forward Secrecy & DHE?` | Determines if a dhparam.pem file will be generated for forward secrecy/DHE and the Nginix SSL config is updated to include the ssl_dhparam line.

If yes to DHE:
* `Enter the DHE key-size to use.` | Determines the key size used in generating the dhparam.pem file. This seems to be more intensive than generating other "key" type files. Higher key sizes will result in noticeably longer times for generation to complete. This shouldn't deter users from using secure key strengths like 2048 or 4096, but if you are just testing the script, lower values might be desirable.

8. `Do you use Let's Encrypt to create a Valid SSL Certificate?` | Determines if LetsEncrypt is used to generate a valid/trusted SSL cert or if a self-signed cert is used. LetsEncrypt certs require the box having a public IP and/or public domain name.

If yes is selected:
* `Enter a valid e-mail for let's encrypt certificate:` | The email address that will be used for generating the LetsEncrypt cert.
* `Enter a valid domain for let's encrypt certificate (ex. gucamole.company.com)` | The domain used by the Guacamole server for access from the web.
* `Enter the Let's Encrypt key-size to use` | The key strength used for the LetsEncrypt SSL cert. I would recommend at least 2048 if not 4096.

If no was selected (for 8):
* `Enter the Self-Signed SSL key-size to use` | The key strength to use for the self signed cert. I would recommend at least 2048 if not 4096 but this is up to the user.

9. `Do you wish to install Guacamole's LDAP Extension?` | Determines if the LDAP extension is installed or not. This provides the ability to authenticate using AD credentials instead of Guacamole's user database. This presumes the AD/LDAP server is already setup and configured.

If yes is selected:


NOTE: Work in Progress 11/14/2018