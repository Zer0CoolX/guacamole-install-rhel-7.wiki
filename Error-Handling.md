The install script for Apache Guacamole now (from build 4/15/2019 on) includes error handling for the installation portion of the script. This provides 2 major benefits:

1. The script now stops on a handled error. Previously the script ran to the end giving the false impression it completed successfully regardless of if there were errors. It will now be clear if the script fails at any stange of the installation.
2. The script will display (and log) the line number of the command that failed in the script and the exit code of the failed command. For commands that are not run as a background process, the full command is also displayed/logged as part of the error message. The log may still display a system generated error with similar information as the scripts error handling above the error handlers message.

The error handling does NOT:

1. Cover anything prior to running the installation aspect of the script. IE: prompts/menus/changing input for prompts, reviewing selections, etc.
2. As per above, does not handle mis-configuration or incorrect information/syntax entered by a person in answer to the menus. The only exception being if a response leads to a command failing during the install process (ex: entering a public domain when using Let's Encrypt cert but misspelling the domain. This will trigger the error handler as the LE challenge/command is likely to fail during installation).
3. This will not explain the cause of the issue. For example it wont tell someone if they entered information incorrectly or provide explanations on how to resolve issues.

If you find what you feel to be a failure during installation not captured by the error handling please file a bug report as per the directions for [How to Report Issues](https://github.com/Zer0CoolX/guacamole-install-rhel/wiki/How-to-Report-Issues-(Bugs,-Feature-Request-and-Help))