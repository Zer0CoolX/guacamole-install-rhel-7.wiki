The Apache Guacamole install script for RHEL 7 and CentOS 7 named `guac-install.sh` is a bash script intended to be used to help automate most of the installation process when setting up Apache Guacamole on a fresh RHEL 7 or CentOS 7 server. The Guacamole installation script provides an interactive, organized and intuitive set of menus to help an administrator configure Apache Guacamole. The goal is to make setting up an Apache Guacamole server as easy as possible while affording advanced options and configurations for additional features and security.

### Software
This Guacamole installation script installs and configures all of the major Guacamole software along with all of its required dependencies and some optional software. The intent is to include all of the software needed to operate Guacamole along with the options/features selected when running the script. All efforts are taken to only include software required for the script, Guacamole and selected features to function.

**Major software installed by the Apache Guacamole install script:**
* `Guacamole Server` - The core of Apache Guacamole. The script downloads the sourcecode `.tar.gz` file direct from Apache's official site and compiles it locally on the server.
* `Guacamole Client` - Web GUI portion of Apache Guacamole. The script downloads the `.war` binary file direct from Apache's official site.
* `MySQL Connector J` - The JDBC driver in `.jar` file format that helps connect the MariaDB back-end database to Guacamole. It is downloaded directly from the MySQL website.
* `Guacamole JDBC (mysql) Extension` - An extension that facilitates communication between the MariaDB back-end database and Guacamole. It is downloaded direct from Apache's official site.
* `MariaDB` - This is the database software used for base authentication by Guacamole. This is downloaded and installed via yum from the available repos.
* `Nginx` - A reverse proxy used to provide a security layer between the internet and Tomcat/Guacamole. Is used to provide and configure HTTPS/SSL. This is acquired by adding the official Nginx repo to yum and installing via yum.
* `Tomcat` - A web server/servlet container used to serve up Guacamole. This is downloaded and installed via yum from the available repos.
* `Java KeyStore (JKS)` - This is used as a repository to safely store security certificates. Need to determine what exactly provides this. Will update.
* `libjpeg-turbo` - libguac uses this package to provide jpeg support, Guacamole will not build without it. Currently downloaded from the official sourceforge page as an `.rpm` package.
* `ffmpeg-devel` - The libavcodec, libavutil, and libswscale libraries provided by FFmpeg are used by guacenc to encode video streams when translating recordings of Guacamole sessions. Without FFmpeg, the guacenc utility will simply not be built.
* `EPEL repo` - "Extra Packages for Enterprise Linux" is a repo that contains additional software not available in the official OS repos.
* `RPMFusion repo` - Another repo that contains additional software not available in the official OS repos.

There are many other smaller/lesser known packages installed by the script not listed above. If you want to review all software installed with the script, I recommend reviewing the source code of the script itself.

**Major Optional/Conditional software installed by the Apache Guacamole installation script:**
* `git` - Installed and used only if the source of install chosen is Git. This is downloaded and installed via yum from the available repos. 
* `Apache Maven` - Only installed and used if the source of install chosen is Git. This is used to build Guacamole Client from Git.
* `Guacamole Auth LDAP Extension` - An extension installed if the LDAP extension was selected for installation. This allows Guacamole to use existing AD/LDAP for authentication (logging in to Guacamole).
* Possibly other Guacamole extensions in the future...

**Note on software versions:**
Software versions depend on what sources they are acquired from. Typically, when downloading the software from the official site or sources outside of a repo, the latest available stable version is chosen. When the software comes from a repo, it is whatever the latest version offered by the repo is, which can often be behind the latest version of that software.