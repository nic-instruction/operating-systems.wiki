Each group will be responsible for completing one of the following final projects, and they will be assigned to you in class.  All projects should be written in bash and work on Linux.



   * "Backup certain types of files" script. This script takes three arguments: a file extension, an origin directory, and a destination directory.  It recursively searches the origin directory for files with the specified file extension and backs them up to the destination directory.  I recommend using the Linux `find` command with the `-exec` option to accomplish the meat of this functionality in your script.

  * "Remove certain types of files" script. This script takes two arguments: a file extension and a target directory name.  The script traverses the target directory and removes all files of the specified type. By default, it should print the name and path of every file it removes.  It should also have a 'quiet' mode where it does not print anything.  I recommend using the Linux `find` command with the `-exec` option to accomplish the meat of this functionality in your script.

  * "What's got my file?" script.  This script takes a file name as an argument and returns the PID of the process and the username of the user who has the file open.  I recommend using `lsof` to accomplish the meat of this task.

  * "Message all logged in users" script.  This script takes a text file path as input and will send its contents to all logged in users, both those logged into the terminal and into a gnome session (note, you will have to use two different mechanisms to accomplish this) I recommend using `wall` for the command line message and `notify-send` for the gui. More info on the gui here: https://www.baeldung.com/linux/script-gui-notification.