I will post my testing results here. This is more a baseline for expected results vs. a fact that a combination will work.

### Testing Procedure
I generally do my testing in 2 VM's, a RHEL and a CentOS based VM (both minimal installs) without a public domain. I will on occasion fire up a RHEL/CentOS VM installed as a "Server with GUI" to help more easily address issues, but generally this is not assumed. These VM's have access to the internet and I have root/sudo abilities on the machines. I snapshot the VM prior to downloading or running the script and revert to that snapshot should the script fail to retest it (and the whole process) over again. I generally set the VM hardware to 4x vCPU's, 4-8GB RAM, ~100GB (or less) HDD, and UEFI boot. These specs are for testing only, for desired specs to use in production check Apache Guacamole documentation.

### The steps I use are as follows:
1. `wget` the `guac-install.sh` script from this Github repo.
1a. Optionally, download a custom extension in .jar format to theme the login page (link to separate repo to come)
2. Set the script to be executable.
3. Execute the script
4. Answer the designated prompts to accomplish the setup I want to test.
5. When the script completes, I load the Guacamole web client on the local network by IP address.
6. If the login page loads, I attempt logins with all the selected authentication methods.

### Default options I always select
* I always install Nginx
* I never use LetsEncrypt
* I always leave the Java KeyStore prompts and the self-signed SSL cert prompts empty (generally you may enter things like country, email address, etc.)

Everything else I try in different combinations. Its possible I may overlook a combination of options.

### Positive Results
If I am able to get to the site locally, the login page loads and login without error I presume that the script is working. This is of course not a perfect method, but even so it is a lengthy process to go through many times over.

### What this method does not uncover
1. I am unable to test that the LetsEncrypt portion of the code works properly. If you have the ability to test this with a public domain please let me know your findings.
2. I do not test that various protocols within Guacamole itself work properly like RDP, SSH, VNC, etc.
3. I do not test "special" configurations that would not be typical, like altering Guacamole or MySQL ports, using LDAPS (encrypted LDAP), applying additional certificates, manually altering config files, etc.
4. I have not tried bare metal installations, as all the testing is done within VM's. I so far have only tested within ESXi.

### Results
Last revised: 11/15/2018

OS Name | OS Ver | Script Build | Guac Src | Guac Ver | MySQL Con Ver | LIBJPEG-turbo VER | Maven Ver |