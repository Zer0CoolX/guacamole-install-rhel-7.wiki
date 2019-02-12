The Apache Guacamole installation script for RHEL 7 and CentOS 7 currently supports using the Guacamole LDAP extension and installing a custom extension. The groundwork and menus have been added for the other official extensions that Guacamole supports.

Currently, the ability to install and configure these extensions is under development within the script. The entries for them exist in the prompts but are not functional yet. Over time, I intend to try and add as many as is possible. It is possible, however, that I may be unable to add some/any of them. This is especially true for extensions that I do not have the means to test myself.

These extensions are currently:
* TOTP
* DUO
* RADIUS
* CAS
* OpenID

It is possible that Apache Guacamole may add new extensions in the future. Should that be the case, expanding the existing framework for menu entries, summary menus, etc. should be pretty easy. Implementing the extension however is the hard part.

As (If) I add new extensions to the script, I will add a page for the extension itself under the "Configuration" heading of the sidebar in the Wiki. This page is a placeholder to act as a notice to what extensions are missing from the script's abilities.