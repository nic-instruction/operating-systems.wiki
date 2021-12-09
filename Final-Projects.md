Each group will be responsible for completing one of the following final projects, and they will be assigned to you in class.  All projects should be written in bash and work on Linux.



   1. "Backup certain types of files" script. This script takes three arguments: a file extension, an origin directory, and a destination directory.  It recursively searches the origin directory for files with the specified file extension and backs them up to the destination directory.  I recommend using the Linux `find` command with the `-exec` option to accomplish the meat of this functionality in your script.

  2. "Remove certain types of files" script. This script takes two arguments: a file extension and a target directory name.  The script traverses the target directory and removes all files of the specified type. By default, it should print the name and path of every file it removes.  It should also have a 'quiet' mode where it does not print anything.  I recommend using the Linux `find` command with the `-exec` option to accomplish the meat of this functionality in your script.

  3. "What's got my file?" script.  This script takes a file name as an argument and returns the PID of the process and the username of the user who has the file open.  I recommend using `lsof` to accomplish the meat of this task.

  4. "Message all logged in users" script.  This script takes a text file path as input and will send its contents to all logged in users, both those logged into the terminal and into a gnome session (note, you will have to use two different mechanisms to accomplish this) I recommend using `wall` for the command line message and `notify-send` for the gui. More info on the gui here: https://www.baeldung.com/linux/script-gui-notification.

  5. "Remove lock file" script.  This script takes a file path as an argument and removes its lockfile.  It prints the location of the lockfile and the username of the user who had it open to the screen.  I recommend using lsof and ps in conjunction to find the lockfile.

  6. "Unlock and recover vim session" script.  Those of you who have been disconnected from a vim session probably know that when you try to get back in you are taken through a tedious process of recovery and deleting a swap file.  This script should save off the original version of the file to `filename.orig` in the same directory where `filename` is the name of the original file, programmatically recover the file from the swap file and remove the swap file.  It should then output an `sdiff` between the files.  This script should take the full path of the file as an argument.  I recommend using `cp`,`vim -r help.txt`, and `sdiff`.