This page will list the latest stable versions and combinations of software tested with the script. This is meant to give a baseline expectation for what should work. Its possible older versions or git/unstable versions of software may work but I cannot test every combination of old and new software. My goal is that the script works 100% with the latest versions of the required software like Guacamole, MySQL Connector, libjpeg-turbo, Maven, RHEL/CentOS, etc.

### Testing Procedure
I generally do my testing in 4 VM's, a RHEL and a CentOS based VM (both minimal installs) with and without a public domain. I will on occasion fire up a RHEL/CentOS VM installed as a "Server with GUI" to help more easily address issues, but generally this is not assumed. These VM's have access to the internet and I have root/sudo abilities on the machines. I snapshot the VM prior to downloading or running the script and revert to that snapshot should the script fail to re-test it (and the whole process) over again. I generally set the VM hardware to 2-4x vCPU's, 2-8GB RAM, ~100GB (or less) HDD, and UEFI boot. These specs are for testing only, for desired specs to use in production check Apache Guacamole documentation.

### The steps I use are as follows:
1. `wget` the `guac-install.sh` script from this Github repo.
1a. Optionally, download a custom extension in .jar format to theme the login page ([Guacamole Customize Login Screen Extension](https://github.com/Zer0CoolX/guacamole-customize-loginscreen-extension))
2. Set the script to be executable.
3. Execute the script
4. Answer the designated prompts to accomplish the setup I want to test.
5. When the script completes, I load the Guacamole web client via public domain if used or locally using IP address.
6. If the login page loads, I attempt logins with all the selected authentication methods.

### Default options I always select
* I always use "/" as the URI.
* I always leave the Java KeyStore prompts and the self-signed SSL cert prompts empty (generally you may enter things like country, email address, etc.)

Everything else I try in different combinations. Its possible I may overlook a combination of options.

### Positive Results
If I am able to get to the site, the login page loads and login without error I presume that the script is working. This is of course not a perfect method, but even so it is a lengthy process to go through many times over. I generally do not setup a connection and test connecting to a client machine.

### What this method does not uncover
1. I do not test that various protocols within Guacamole itself work properly like RDP, SSH, VNC, etc.
2. I do not test "special" configurations that would not be typical, like altering Guacamole or MySQL ports, applying additional certificates, manually altering config files, etc.
3. I have not tried bare metal installations, as all the testing is done within VM's. I so far have only tested within ESXi and KVM.

### Results
Last revised: 1/28/2019

I will be listing OS name/version, Guacamole version, MySQL connector, libjpeg-turbo and Maven. The below should work, I would recommend using the latest, tested and stable software for production use.

* **RHEL:** 7.6
* **CentOS:** 7.6
* **Guac Ver:** Stable 1.0.0
* **MySQL Connector:** 8.0.13
* **LIBJPEG-Turbo:** 2.0.1
* **Maven:** 3.6.0