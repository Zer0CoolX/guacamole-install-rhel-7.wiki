I will post my testing results here. This is more a baseline for expected results vs. a fact that a combination will work.

If you can help test I would greatly appreciate it. Especially if you are able to test aspects of the script that I cannot regularly, like LetsEncrypt (I am trying to work out a way to test this myself).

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
Last revised: 1/11/2019

I generally test many different combination of options, so I will list only OS name/ver, Guacamole source, Guacamole version, MySQL Connector, libjpeg-turbo and Maven. Eventually I may build a spreadsheet to better track my testing efforts.

All of the below should generally work. I would recommend using the latest, tested versions of stable software for production use.

* **RHEL:** 7.4, 7.5, 7.6
* **CentOS:** 7.4, 7.5, 7.6
* **Guac Src/Ver:** Stable (0.9.14, 1.0.0), Git (1.0.0)
* **MySQL Connector:** 5.1.46, 5.1.47, 8.0.12, 8.0.13
* **LIBJPEG-Turbo:** 1.5.3, 2.0.0, 2.0.1
* **Maven:** 3.6.0