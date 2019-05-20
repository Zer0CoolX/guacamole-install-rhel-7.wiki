The Apache Guacamole install script for RHEL 7 and CentOS 7 named `guac-install.sh` is a bash script intended to be used to help automate most of the installation process when setting up Apache Guacamole on a fresh RHEL 7 or CentOS 7 server. The Guacamole installation script provides an interactive, organized and intuitive set of menus to help an administrator configure Apache Guacamole. The goal is to make setting up an Apache Guacamole server as easy as possible while affording advanced options and configurations for additional features and security.

For information on what software gets installed by the script see the [Installed Software](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/Installed-Software) wiki page.

### Features
Below is a list of some of the major features offered by using this Apache Guacamole install script.

* Simplifies the process of installing Apache Guacamole and other software required for a complete implementation.
* Guided, interactive menu system prompts for all the information required to properly configure Apache Guacamole.
* Menu system allows for review and adjustment of parameters prior to running.
* Option to acquire a Let's Encrypt SSL certificate (with automated renewal).
* Alternatively, generate and use a self-signed SSL certificate (or no certificate to configure SSL manually).
* Nginx configured for a high level of security with an option for even greater security using only 256-bit or greater ciphers. Includes HSTS, forcing HTTPS, OCSP Stapling (when using a Let's Encrypt cert), and more. See the [Nginx](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/Nginx-Configuration) wiki page for details.
* Nginx Content-Security-Policy (CSP) option to enable/disable CSP. Scores A+, 100/100 on Mozilla Observatory test. See the [CSP](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/Content-Security-Policy-(CSP)) wiki page for details.
* Ability to change the URI path using Nginx. In other words, customize the portion of the URL after the public domain, hostname or IP used to access the Guacamole web client. IE: `https://mydomain.com` vs `https://mydomain.com/guacamole/` or `https://mydomain.com/mycustomURI/`
* MariaDB authentication by default, completely configured for use with Apache Guacamole.
* MariaDB hardened using `mysql_secure_installation` command automatically.
* Tomcat configured automatically for use with Guacamole and Nginx.
* Option to install and configure the LDAP extension for using existing AD/LDAP credentials for authentication without needing to alter the existing (and separate) AD/LDAPS server/database.
* When using LDAP, support for LDAPS, LDAP over SSL. More information on LDAP/LDAPS configuration can be see on the [LDAP and LDAPS](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/LDAP-or-LDAPS-Authentication) wiki page.
* SELinux enabled and properly configured with the correct booleans and context for Apache Guacamole and the accompanying software to operate.
* Firewalld ports opened for HTTP, HTTPS, ports 8080 and 8443 automatically.
* Option to install a custom Guacamole extension from a local `.jar` file, like my [Apache Guacamole Login Branding extension template](https://github.com/Zer0CoolX/guacamole-customize-loginscreen-extension).
* Guacamole script generates a log of its activities to help with troubleshooting. More detail on the [Logs](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/Logs) wiki page.
* Error handling covering the installation process. On error the line that failed and exit code are displayed and logged and the script stops. If the failed line was not run as a background process the exact command is listed as well.

### Anticipated Features & Requests
To get a glimpse at my plans for the future of the script see the [To-Do](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/To-Do:-Planned-and-Desired-Features) wiki page. If you have an idea for a feature that would benefit the majority of users, see the [How to Report Issues](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/How-to-Report-Issues-(Bugs,-Feature-Request-and-Help)) wiki page and if applicable fill out an Issue using the "Feature request" template.