### Common Mistakes



### Known Issues
* MySQL Connector 8.x can have issues with MariaDB in some configurations. It is possible to solve this by either using a 5.x version of MySQL Connector or by setting the server timezone to UTC; `timedatectl set-timezone UTC` and `systemctl restart mariadb`. More recent tests (11/14/2018) on RHEL/CentOS (7.5+), MariaDB and MySQL Connector 8.0.13 did not exhibit this issue.
* If setup the script finishes without errors on screen or in its log but the login screen for the web client is blank, then its likely that the LDAP config or MariaDB are not configured correctly. Check the `etc/guacamole/guacamole.properties` file and ensure all parameters are correct. This usually is the result of a typo in the LDAP parameters.