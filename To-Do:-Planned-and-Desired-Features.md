I am using the Github feature "Projects" to keep track of planned, in progress, completed and cancelled features for the Guacamole installation script. This will make it easier to keep track of and maintain a history of various features.

The [To-Do: planned and Desired Features](https://github.com/Zer0CoolX/guacamole-install-rhel/projects/2) project board will be the up-to-date place to keep track of activity regarding upcoming, in progress and completed features.

I base these plans on my own ideas, suggestions/requests from users and various sources on the internet. If you have an idea please read over [How to Report Issues](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/How-to-Report-Issues-(Bugs,-Feature-Request-and-Help)) for details on how to suggest or request features.

### What this Guacamole script is NOT
1. This script will always be for fresh installs and not updating. I may in the future develop a separate script to perform updates/upgrades.
2. I have no plans to account for distro's other than RHEL/CentOS. I also have no plans to account for versions prior to 7.x.
3. I have no plans to account for older versions of Guacamole (especially pre-Apache) or the dependent software.
4. I have no plans to use alternatives to the software being used, like an alternative to Nginx. That doesn't mean I wont change what software is used in the future, only that if I do so it will be out of need and not providing options.
5. I have no plans to make this script work offline from local packages/sources. It hypothetically could be modified to do so, possibly even by just changing the variables for various URL's and package names, but it is not within the scope of my goals with the script.
6. I do not intend to change course and turn this script into anything other than a bash script, like an Ansible playbook. My intention is to make this usable by the widest range of people with as few additional requirements or existing infrastructure as possible. A bash script ensures that this can be used on a minimal install of RHEL/CentOS without requiring additional packages or other servers/software already setup (just to run the Guacamole install).