Some of the parameters used by the script are not prompted for when the script is run but instead read from variables in the script that should be reviewed and verified prior to any attempt to run the script. This page will describe those variables and other aspects of the script that should be checked prior to running the script for the best results. I will not cover every single variable, just the major ones that should be commonly reviewed. I do highly recommend looking over the full script and ensuring it meets your needs and standards.

### Important Variables
I will try and list these in the same basic order they appear within the script starting at the top.

* **SCRIPT_BUILD** - This is the date in yyyy_mm_dd that the script was last modified. This acts essentially like a version number to be able to distinguish between 2 copies of the script which is most up to date.
* **ADM_POC** - A string used to display a point of contact upon completion. Helpful if the person running the install script is not the same person who has acquired or modified it. It will let the person running the script know whom to seek out for help. It can be left as is should this not apply.
* **GUAC_STBL_VER** - This is/should be the latest version number as per the official Apache Guacamole site [here](https://guacamole.apache.org/releases/). You may however decide to set it to a prior version (however, I only test the script using the latest stable release). This is manually updated so be sure to check the site and adjust this variable prior to running the script, in case a new release has come out since downloading the script.
* **MYSQL_CON_VER** - The version of the MySQL Connector from [here](https://dev.mysql.com/downloads/connector/j/8.0.html). 5.x and 8.x versions may be valid though I only test using the latest version.
* ~~**LIBJPEG_VER** - The latest version of the libjpeg-turbo from [here](https://sourceforge.net/projects/libjpeg-turbo/). I only test using the latest version.~~ Changed (6/5/2019) - libjpeg-turbo is now installed from the official libjpeg-turbo repo, installing the latest stable version of libjpeg-turbo at the time and having it updated via `yum update` when available. As such, there is no longer a variable to set which version is used.
* **MAVEN_VER** - The latest version of Apache Maven from [here](https://maven.apache.org/download.cgi). This is only used when git is used as the source for Guacamole. I only test using the latest version.
* **GUAC_PORT** and **MYSQL_PORT** - The ports used by Guacamole itself and MySQL. Typically these can be left as is.

### Other Variables
There are many other variables used by the Guacamole instillation script. Many of the variables with "DEF" in the name are used as placeholder, default values for variables that the user running the script will be prompted for. These can be altered if you want the default to be something different.

All other variables should be left as is unless you are sure of what you are doing. It is unlikely these variables will need to be changed, and in the event they do need to be will likely be changed and tested by me with the script updated in the Github repo.

### Considerations
Overall, the most frequent changes for most people will be to the versions of software used, the default credentials and maybe ports. I tend to check the versions of the stable version of Guacamole, MySQL Connector, libjpeg-turbo and Maven with some regularity and update the script for the newest tested versions when possible.