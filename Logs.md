The script generates a log file throughout its progress. The path to the log file comes from the variable `FILENAME` which is generally stored in the directory the script was run from. The file name itself is in the format `guacamole-${GUAC_VER}_dd-yy-mm`, ex: `guacamole-0.9.14_15-2018-11` and is stored in the `logfile` variable with a .log extension. ex: `guacamole-0.9.14_15-2018-11.log`.

This file should consist of all the stdout and stderr output from most of the commands in the script as well as the echo'd "stages" of the script. It does not log your responses to the prompts at the start of the script and thus should not store any passwords entered other than the default Guacamole user name and password which is displayed upon completion and is highly recommended it should be changed.

The log file is much more complete than what is displayed on screen during the script.

In the event of a failure during the script, this log file should be the first thing to check in an effort to resolve problems with the script. If you find commands that do not output information into the log let me know (via an issue using the BUG template) so I can try and work out a way for the log to capture the missing command or output.

Once the script has run and the server has been tested to satisfaction, the log file should be moved off the system or deleted. Despite the fact that it should not contain any credentials it may contain other information that could compromise a system in the wrong hands.