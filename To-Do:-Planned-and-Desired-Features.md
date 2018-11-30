Here I will list (or brain dump) ideas and plans I have for the future of the script. Some of this may be things I intend to do on my own, others are things I may need community help to accomplish. Nothing on this page is a guarantee or promise that a feature will be added. This is only representative of things I would like to incorporate into the script.

### Desired/Planned
1. ~~Check for root/sudo prior to running. I would like to test for this when the script is run and back out of the script with a message to the user to run it as root/sudo.~~ Added: 11/20/2018
2. Adjust the script to install Certbot from the Distro's repository instead of downloading the standalone version. This should allow for Certbot to auto-renew certs instead of requiring manual renewal every 90 days. To do this I first need the ability to test LetEncrypt/Certbot myself.
3. Possibly alter the default Guacamole admin credentials. Maybe randomize both so they aren't easily guessed by an attacker if the default account isn't removed/disabled after install. The downside is this may make it harder for people to access the default admin account down the road if needed.
4. ~~Remove the `iptables` portion of the script and assume `firewalld`.~~ Changed: 11/26/2018
5. ~~Remove checks for OS versions lower than 7.x which use old methods of activating services, etc. Basically assume version 7.x or up.~~ Changed: 11/26/2018
6. ~~Adding options to setup LDAPS (encrypted LDAP) including the proper configuration file entries and specifying the certificate to use.~~ Added: 11/27/2018
7. Adding a prompt for the `ldap-user-search-filter` parameter in `guacamole.properties` to allow filtering LDAP results returned for users in Guacamole when using LDAP. This would be an LDAP query string like (Example): `(&(objectCategory=person)(objectClass=user)(userAccountControl=512))` which would return only user accounts that are active and whos password expires. The prompt should allow for a manually entered LDAP query string.
8. Considering removing the prompt to install Nginx and making it assumed, IE: always install and configure Nginx. The prompts for how to configure it would stay, but the option to run the script without installing Nginx would be removed.
9. Possibly create a more dynamic kind of Installation Menu in which options are better grouped into sub options vs the current state of every option being visible on screen the whole time. Also allowing to change options and review current selections prior to running the script, including a confirmation to run the script.
10. Adding options to install and configure additional extensions. This is very much a long term idea, as implementing additional extensions would take research and the means to test them. It is possible I may add all, some or none of the other extensions.
11. Improve on the Nginx "more secure" config and get it to 100% on the 4 categories tested by Qualys SSL Labs SSL test. This will likely mean adding a few parameters to the config and adjusting ciphers, etc.
 
### Things I have decided against doing in this script
1. This script will always be for fresh installs and not updating. I may in the future develop a separate script in a separate Github repo to perform updates/upgrades.
2. I have no plans to account for distro's other than RHEL/CentOS. I also have no plans to account for versions prior to 7.x.
3. I have no plans to account for older versions of Guacamole (especially pre-Apache) or the dependent software.
4. I have no plans to use alternatives to the software being used, like an alternative to Nginx. That doesn't mean I wont change what software is used in the future, only that if I do so it will be out of need and not providing options.
5. I have no plans to make this script work offline from local packages/sources. It hypothetically could be modified to do so, possibly even by just changing the variables for various URL's and package names, but it is not within the scope of my goals with the script.

### If you have an idea, share it
If you have an idea for making the script better for the majority of users and not just a narrow personal need, please share it. My goal is to have this script be a solid option for many people to get Guacamole up and running with minimal manual configuration. Thanks