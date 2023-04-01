This page covers commands related to the filesystem. These commands are used to interact with folders and their children, to read and edit files, and other such operations.

> Note: Most of the commands accept paths as arguments (i.e. "/home/person1/file.txt"), the target does not have to be within the current folder. As well, in a path the character '.' refers to the current folder at that point in the path, and '..' refers to the parent of the current folder within the path. This means that '..' can be used in commands to refer to the parent of the current folder.

### Cat
* Usage: cat [file]
* Description: This command is used to read the contents of a file. 

### Cd
* Usage: cd [folder]
* Description: This command moves the currently selected folder to the targeted folder. This is done for a variety of reasons, the foremost of which is to ensure convenience with other filesystem commands. The path of the selected folder is often automatically added to given paths in other commands, as well as this command, and therefore objects targeted in other commands can be given with simply a name instead of a full rendition of their path every single time. If no folder name is given, then the current folder is set to the root folder.

### Ls
* Usage: ls [folder] (optional)
* Description: This command lists all objects present in the targeted folder. Files are listed in green, while folders are listed in blue. If there is no argument in the first position the current folder is used as a target.

### Mkdir
* Usage: mkdir [name]
* Description: This command creates a directory of the given name. The name can be given as a path in order to create the directory as a child of a folder other than the currently selected one.

### Mkfile
* Usage: mkfile [name]
* Description: This command creates a file at the given path and of the given name, similarly to mkdir.

### Open
* Usage: open [path]
* Description: This command opens a given directory on the host filesystem, allowing you to explore the machines files with your default file browser.

### Rm
* Usage: rm [file]
* Description: This command deletes a file from the filesystem. It will not ask for confirmation when used, be careful.

### Rmdir
* Usage: rmdir [folder]
* Description: This command will delete a folder from the filesystem. It will not ask for confirmation when used, be careful.