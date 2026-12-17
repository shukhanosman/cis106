# CIS-106 Final Exam Study Notes

## GIT CLONE COMMAND (`git clone`)

The `git clone` command is used to download a copy of a repository from GitHub to a local computer.

- **Usage**
  - Used to download a repository from GitHub.
  - It creates a local copy of the repository.
  - It allows you to work with repository files on your computer.
  - It is useful when starting work on an existing GitHub project.

- **Formula**
  - `git clone repository_URL`
  - `git clone repository_URL directory_name`

- **Examples** 
  - Clone a GitHub repository:
    - `git clone https://github.com/shukhanosman/Debian_website.git`
  - Enter the downloaded repository:
    - `cd Debian_website`

![image](git_clone.png)

---

## GIT COMMANDS (`git`)

Git commands are used to manage changes in a project and synchronize files between a local computer and GitHub.

- **Usage**
  - Used to check the status of files.
  - It allows you to stage and commit changes.
  - It can upload local changes to GitHub.
  - It can download updates from a remote repository.

- **Formula**
  - `git status`
  - `git add .`
  - `git commit -m "message"`
  - `git push`
  - `git pull`
  - `git log`

- **Examples**
  - Check the status of a repository:
    - `git status`
  - Add all changed files:
    - `git add .`
  - Commit changes:
    - `git commit -m "Added study notes"`
  - Upload changes to GitHub:
    - `git push`
  - Download the latest changes:
    - `git pull`
  - View previous commits:
    - `git log`

---

## MARKDOWN FORMATTING

Markdown is a lightweight markup language used to format text. It is commonly used for documentation, README files, and notes on GitHub.

- **Usage**
  - Used to create headings and subheadings.
  - It can make text bold or italic.
  - It allows you to create lists and tables.
  - It can insert hyperlinks and images.
  - It is useful for creating organized documentation.

- **Formula**
  - `# Heading`
  - `## Subheading`
  - `**Bold text**`
  - `*Italic text*`
  - `- List item`
  - `[Link text](URL)`
  - `![Image description](image_path)`

- **Examples**
  - Create a main heading:
    - `# Linux Notes`
  - Create a second-level heading:
    - `## Debian Commands`
  - Make text bold:
    - `**Important Information**`
  - Make text italic:
    - `*Important Information*`
  - Create a bullet list:
    - `- First item`
    - `- Second item`
  - Add a hyperlink:
    - `[Visit GitHub](https://github.com)`
  - Add an image:
    - `![Debian Logo](images/debian.png)`

---

## PANDOC COMMAND (`pandoc`)

The `pandoc` command is used to convert documents from one format to another. It can convert Markdown files into PDF and HTML documents.

- **Usage**
  - Used to convert Markdown files into PDF files.
  - It can convert Markdown into HTML.
  - It supports different document formats.
  - It is useful when preparing documents for submission or sharing.

- **Formula**
  - `pandoc input.md -o output.pdf`
  - `pandoc input.md -o output.html`

- **Examples**
  - Install Pandoc:
    - `sudo apt install pandoc`
  - Convert Markdown into PDF:
    - `pandoc finalNotes.md -o finalNotes.pdf`
  - Convert Markdown into HTML:
    - `pandoc finalNotes.md -o finalNotes.html`
![pandoc](pandoc.png)
---

## ZIP COMMAND (`zip`)

The `zip` command is used to compress files and directories into a ZIP archive. This helps organize files and reduce their storage size.

- **Usage**
  - Used to compress one or more files.
  - It can compress an entire directory.
  - It is useful when sharing or backing up multiple files.
  - The `-r` option allows you to compress directories and their contents.

- **Formula**
  - `zip archive.zip filename`
  - `zip -r archive.zip directory_name`

- **Examples**
  - Install ZIP:
    - `sudo apt install zip`
  - Compress one file:
    - `zip backup.zip notes.txt`
  - Compress multiple files:
    - `zip backup.zip file1.txt file2.txt`
  - Compress an entire directory:
    - `zip -r backup.zip Documents/`

![image](zip_file.png)

---

## UNZIP COMMAND (`unzip`)

The `unzip` command is used to extract files from a ZIP archive.

- **Usage**
  - Used to extract compressed ZIP files.
  - It can display the contents of a ZIP archive.
  - It is useful when receiving compressed files from another person.
  - It can extract files into a specific directory.

- **Formula**
  - `unzip archive.zip`
  - `unzip archive.zip -d directory_name`
  - `unzip -l archive.zip`

- **Examples**
  - Install UNZIP:
    - `sudo apt install unzip`
  - Extract a ZIP file:
    - `unzip backup.zip`
  - Extract files into a directory:
    - `unzip backup.zip -d Documents/`
  - List the contents of a ZIP file:
    - `unzip -l backup.zip`

![image](unzip_file.png)

---

## ABSOLUTE AND RELATIVE PATHS

A path identifies the location of a file or directory in the Linux file system.

- **Usage**
  - An absolute path starts from the root directory `/`.
  - A relative path starts from the current working directory.
  - Paths are used when opening, moving, copying, or accessing files.
  - They help Linux locate files and directories.

- **Formula**
  - Absolute path: `/directory/subdirectory/filename`
  - Relative path: `directory/filename`
  - Current directory: `.`
  - Parent directory: `..`
  - Home directory: `~`

- **Examples**
  - Use an absolute path:
    - `/home/osman/Documents/notes.txt`
  - Use a relative path:
    - `Documents/notes.txt`
  - Refer to the current directory:
    - `./script.sh`
  - Move to the parent directory:
    - `cd ..`
  - Move to the home directory:
    - `cd ~`

---

## PWD COMMAND (`pwd`)

The `pwd` command displays the full path of the current working directory.

- **Usage**
  - Used to identify the current directory.
  - It displays the absolute path.
  - It is useful when working with multiple directories.
  - It helps confirm your current location in the Linux file system.

- **Formula**
  - `pwd`

- **Examples**
  - Display the current directory:
    - `pwd`
  - Example output:
    - `/home/osman/Documents`

---

## CD COMMAND (`cd`)

The `cd` command is used to change the current working directory.

- **Usage**
  - Used to move between directories.
  - It can move to the home directory.
  - It can move to the parent directory.
  - It is useful when navigating the Linux file system.

- **Formula**
  - `cd directory_name`
  - `cd ..`
  - `cd ~`
  - `cd /absolute/path`

- **Examples**
  - Move into Documents:
    - `cd Documents`
  - Move to the parent directory:
    - `cd ..`
  - Move to the home directory:
    - `cd ~`
  - Move to the root directory:
    - `cd /`

---

## MAN COMMAND (`man`)

The `man` command displays the manual page for a Linux command. It provides information about how commands work and which options are available.

- **Usage**
  - Used to learn how a command works.
  - It displays command descriptions and available options.
  - It provides syntax and examples for many commands.
  - It is useful when you need help using an unfamiliar command.

- **Formula**
  - `man command`
  - `man -k keyword`

- **Examples**
  - Display the manual page for `ls`:
    - `man ls`
  - Display the manual page for `grep`:
    - `man grep`
  - Display the manual page for `mkdir`:
    - `man mkdir`
  - Search manual page descriptions for networking:
    - `man -k network`
![image](man_grep.png)
---

## APROPOS COMMAND (`apropos`)

The `apropos` command searches manual page descriptions for a specific keyword. It helps find commands related to a particular subject.

- **Usage**
  - Used to search for commands by keyword.
  - It displays commands related to the searched topic.
  - It is useful when you know what you want to do but do not know the command name.

- **Formula**
  - `apropos keyword`

- **Examples**
  - Search for commands related to networking:
    - `apropos network`
  - Search for commands related to files:
    - `apropos file`
  - Search for commands related to directories:
    - `apropos directory`

---

## OUTPUT REDIRECTION (`>`)

The greater-than symbol `>` redirects command output into a file. It creates a new file or overwrites the contents of an existing file.

- **Usage**
  - Used to save command output into a file.
  - It creates a file if the file does not exist.
  - It overwrites existing file contents.
  - It is useful when saving command results.

- **Formula**
  - `command > filename`

- **Examples**
  - Save the directory listing into a file:
    - `ls > files.txt`
  - Save the current date into a file:
    - `date > date.txt`
  - Save the current directory into a file:
    - `pwd > location.txt`
  - Display the saved information:
    - `cat files.txt`

---

## APPEND REDIRECTION (`>>`)

The double greater-than symbol `>>` adds command output to the end of an existing file without deleting its previous contents.

- **Usage**
  - Used to append information to a file.
  - It does not overwrite existing content.
  - It creates a file if it does not already exist.
  - It is useful when collecting information from multiple commands.

- **Formula**
  - `command >> filename`

- **Examples**
  - Add the current date to a file:
    - `date >> information.txt`
  - Add the current username:
    - `whoami >> information.txt`
  - Add the current directory:
    - `pwd >> information.txt`
  - Display the file contents:
    - `cat information.txt`

---

## PIPE OPERATOR (`|`)

The pipe operator sends the output of one command as the input of another command.

- **Usage**
  - Used to connect two or more commands.
  - It allows one command to process the output of another command.
  - It is useful for filtering and organizing command output.
  - It helps perform multiple operations in one command line.

- **Formula**
  - `command1 | command2`
  - `command1 | command2 | command3`

- **Examples**
  - Display a directory listing one screen at a time:
    - `ls -l | less`
  - Search running processes for Firefox:
    - `ps aux | grep firefox`
  - Count the lines of command output:
    - `ls | wc -l`
  - Search a file for the word Linux:
    - `cat notes.txt | grep "Linux"`

---

## ECHO COMMAND (`echo`)

The `echo` command displays text or variable values in the terminal. It can also send text into a file using redirection.

- **Usage**
  - Used to display messages in the terminal.
  - It can display the value of a variable.
  - It can write text into a file using redirection.
  - It is commonly used in shell scripts.

- **Formula**
  - `echo "text"`
  - `echo $variable`
  - `echo "text" > filename`
  - `echo "text" >> filename`

- **Examples**
  - Display a message:
    - `echo "Hello Linux"`
  - Display the current username:
    - `echo $USER`
  - Write text into a new file:
    - `echo "Hello Linux" > hello.txt`
  - Add text to an existing file:
    - `echo "Welcome to Debian" >> hello.txt`
![image](echo.png)

---

## WILDCARDS

Wildcards are special characters used to match filenames and patterns. They make it easier to work with multiple files.

- **Usage**
  - Used to select files with similar names.
  - The `*` character matches zero or more characters.
  - The `?` character matches exactly one character.
  - Square brackets match one character from a specified group.
  - They are useful when working with many files.

- **Formula**
  - `*`
  - `?`
  - `[abc]`
  - `[0-9]`

- **Examples**
  - Display all files ending in `.txt`:
    - `ls *.txt`
  - Display files beginning with `file` followed by one character:
    - `ls file?`
  - Display files beginning with `a`, `b`, or `c`:
    - `ls [abc]*`
  - Display files beginning with a number:
    - `ls [0-9]*`
![image](wildcards.png)

---

## BRACE EXPANSION

Brace expansion allows the shell to generate multiple strings from one command. It is useful for creating several files or directories at once.

- **Usage**
  - Used to generate multiple filenames.
  - It can create several directories with one command.
  - It can generate a sequence of numbers or letters.
  - It saves time when creating groups of files or directories.

- **Formula**
  - `{word1,word2,word3}`
  - `{1..number}`
  - `{A..Z}`

- **Examples**
  - Create three directories:
    - `mkdir {Documents,Pictures,Videos}`
  - Create five empty files:
    - `touch file{1..5}.txt`
  - Display letters from A to E:
    - `echo {A..E}`
  - Create several folders:
    - `mkdir folder{1..4}`
![image](brace_expansion.png)
---

## NANO COMMAND (`nano`)

The `nano` command opens a simple text editor in the terminal. It allows users to create and edit text files.

- **Usage**
  - Used to create new text files.
  - It can edit existing files.
  - It allows users to write shell scripts.
  - It is useful when editing files directly from the terminal.

- **Formula**
  - `nano filename`

- **Examples**
  - Create a new file:
    - `nano notes.txt`
  - Edit an existing file:
    - `nano script.sh`
  - Save changes:
    - `Ctrl + O`
  - Exit Nano:
    - `Ctrl + X`
![nano](nano.png)
---

## CHMOD COMMAND (`chmod`)

The `chmod` command changes the permissions of files and directories in Linux.

- **Usage**
  - Used to give or remove file permissions.
  - It can make a script executable.
  - It controls who can read, write, or execute a file.
  - It is useful when managing access to files.

- **Formula**
  - `chmod permissions filename`
  - `chmod +x filename`
  - `chmod -x filename`

- **Examples**
  - Make a script executable:
    - `chmod +x hello.sh`
  - Remove executable permission:
    - `chmod -x hello.sh`
  - Give the owner read, write, and execute permissions:
    - `chmod 700 hello.sh`

---

## SHELL SCRIPT

A shell script is a file that contains Linux commands. It allows users to execute multiple commands by running one script.

- **Usage**
  - Used to automate repeated tasks.
  - It can execute multiple Linux commands.
  - It can display messages and work with variables.
  - It is useful for saving time when performing regular tasks.

- **Formula**
  - `#!/bin/bash`
  - `echo "message"`
  - `chmod +x script.sh`
  - `./script.sh`

- **Examples**
  - Create a shell script:
    - `nano hello.sh`
  - Add the following code to the file:

    ```bash
    #!/bin/bash

    echo "Hello World"
    ```

  - Give the script permission to execute:
    - `chmod +x hello.sh`
  - Run the script:
    - `./hello.sh`
  - Expected output:
    - `Hello World`

---

## VARIABLES IN SHELL SCRIPTS

Variables are used to store information that can be accessed and reused in a shell script.

- **Usage**
  - Used to store text or numbers.
  - Variables make scripts easier to update.
  - The `$` symbol is used to access a variable's value.
  - They are useful when working with user information and calculations.

- **Formula**
  - `variable_name="value"`
  - `echo $variable_name`
  - `result=$((number1 + number2))`

- **Examples**
  - Create a variable:
    - `name="Osman"`
  - Display a variable:
    - `echo $name`
  - Create a script with a variable:

    ```bash
    #!/bin/bash

    name="Osman"

    echo "Hello $name"
    ```

  - Perform a calculation:

    ```bash
    #!/bin/bash

    num1=10
    num2=5

    result=$((num1 + num2))

    echo "The result is $result"
    ```

---

## AWK COMMAND (`awk`)

The `awk` command is used to search, process, and display text from files or command output. It is commonly used to work with columns.

- **Usage**
  - Used to extract specific columns from text.
  - It can process information from files.
  - It is useful when working with structured text.
  - It can display selected fields from each line.

- **Formula**
  - `awk '{print $1}' filename`
  - `awk '{print $1, $2}' filename`
  - `awk -F',' '{print $1}' filename`

- **Examples**
  - Display the first column:
    - `awk '{print $1}' students.txt`
  - Display the first and second columns:
    - `awk '{print $1, $2}' students.txt`
  - Display the first field of a comma-separated file:
    - `awk -F',' '{print $1}' students.csv`

---

## CAT COMMAND (`cat`)

The `cat` command is used to display the contents of a file in the terminal. It can also create files and combine multiple files.

- **Usage**
  - Used to read and display the contents of text files directly in the terminal.
  - It can combine the contents of multiple files into one output.
  - It can also create a new file or add text to an existing file using redirection.
  - It is useful when you want to quickly view or work with file contents without opening a text editor.

- **Formula**
  - `cat filename`
  - `cat > filename`
  - `cat file1 file2`
  - `cat -n filename`

- **Examples**
  - Display the contents of a file:
    - `cat notes.txt`
  - Display the contents of two files:
    - `cat file1.txt file2.txt`
  - Create a new file:
    - `cat > newfile.txt`
  - Display line numbers:
    - `cat -n notes.txt`
- ![cat](cat.png)

---

## CP COMMAND (`cp`)

The `cp` command is used to copy files and directories from one location to another.

- **Usage**
  - Used to create copies of files.
  - It can copy multiple files.
  - The `-r` option allows it to copy directories and their contents.
  - It is useful when creating backups or moving copies of important files.

- **Formula**
  - `cp source destination`
  - `cp file1 file2 directory`
  - `cp -r source_directory destination_directory`

- **Examples**
  - Copy a file:
    - `cp notes.txt backup.txt`
  - Copy a file into another directory:
    - `cp notes.txt Documents/`
  - Copy an entire directory:
    - `cp -r Documents/ Backup/`

---

## CUT COMMAND (`cut`)

The `cut` command is used to extract specific sections, fields, or characters from each line of a file.

- **Usage**
  - Used to extract specific columns, fields, or characters from lines of text.
  - It is useful when working with organized data, such as CSV files.
  - It allows you to display only the information you need instead of showing the entire line.
  - The `-d` option specifies the delimiter, while the `-f` option selects the field.

- **Formula**
  - `cut -d 'delimiter' -f field_number filename`
  - `cut -c character_range filename`

- **Examples**
  - Display the first field separated by commas:
    - `cut -d ',' -f 1 students.csv`
  - Display the second field separated by commas:
    - `cut -d ',' -f 2 students.csv`
  - Display the first three characters:
    - `cut -c 1-3 names.txt`
  - Display the first and third fields:
    - `cut -d ',' -f 1,3 students.csv`

---

## GREP COMMAND (`grep`)

The `grep` command is used to search for specific words or patterns in files or command output.

- **Usage**
  - Used to find specific words or text in a file.
  - The `-i` option searches without considering uppercase or lowercase letters.
  - The `-n` option displays matching line numbers.
  - It is useful when searching large files for specific information.

- **Formula**
  - `grep "word" filename`
  - `grep -i "word" filename`
  - `grep -n "word" filename`
  - `grep -r "word" directory`

- **Examples**
  - Search for the word Linux:
    - `grep "Linux" notes.txt`
  - Search without case sensitivity:
    - `grep -i "linux" notes.txt`
  - Display matching line numbers:
    - `grep -n "Linux" notes.txt`
  - Search through files in a directory:
    - `grep -r "Linux" Documents/`

---

## HEAD COMMAND (`head`)

The `head` command displays the first 10 lines of a file by default. It can also display a specific number of lines.

- **Usage**
  - Used to view the beginning of a file without displaying the entire content.
  - By default, it displays the first 10 lines.
  - It is useful when you only need to check the first few lines of a large file.

- **Formula**
  - `head filename`
  - `head -n number filename`

- **Examples**
  - Display the first 10 lines:
    - `head notes.txt`
  - Display the first 5 lines:
    - `head -n 5 notes.txt`
  - Display the first 3 lines:
    - `head -n 3 students.txt`

---

## LS COMMAND (`ls`)

The `ls` command is used to list files and directories in the current directory or a specified location.

- **Usage**
  - Used to view files and directories.
  - The `-l` option displays detailed information.
  - The `-a` option displays hidden files.
  - The `-h` option displays file sizes in a human-readable format.
  - It is useful when checking the contents of a directory.

- **Formula**
  - `ls`
  - `ls -l`
  - `ls -a`
  - `ls -lh`

- **Examples**
  - List files and directories:
    - `ls`
  - Display detailed information:
    - `ls -l`
  - Display hidden files:
    - `ls -a`
  - Display file sizes in a readable format:
    - `ls -lh`
  - List files in another directory:
    - `ls Documents/`

---

## MKDIR COMMAND (`mkdir`)

The `mkdir` command is used to create new directories in Linux.

- **Usage**
  - Used to create a new directory.
  - It can create multiple directories at once.
  - The `-p` option creates parent directories when needed.
  - It is useful for organizing files into folders.

- **Formula**
  - `mkdir directory_name`
  - `mkdir directory1 directory2`
  - `mkdir -p parent/child`

- **Examples**
  - Create a directory:
    - `mkdir Documents`
  - Create multiple directories:
    - `mkdir Pictures Videos Music`
  - Create parent and child directories:
    - `mkdir -p Projects/Linux/Notes`
- ![mkdir -p](mkdir-p.png)

---

## MV COMMAND (`mv`)

The `mv` command is used to move or rename files and directories.

- **Usage**
  - Used to move files from one directory to another.
  - It can rename files.
  - It can move entire directories.
  - It is useful for organizing files and changing filenames.

- **Formula**
  - `mv source destination`
  - `mv old_name new_name`

- **Examples**
  - Move a file into Documents:
    - `mv notes.txt Documents/`
  - Rename a file:
    - `mv oldname.txt newname.txt`
  - Move a directory:
    - `mv Pictures/ Documents/`
![move-file-dir](move-file-dir.png)
---

## TAC COMMAND (`tac`)

The `tac` command displays the contents of a file in reverse order. It prints the last line first and the first line last.

- **Usage**
  - Used when you want to read a file from the bottom to the top.
  - It displays the last line first and continues upward.
  - It is useful for checking information in reverse order, such as recent entries in a file.

- **Formula**
  - `tac filename`

- **Examples**
  - Display a file in reverse order:
    - `tac notes.txt`
  - Display another file in reverse order:
    - `tac names.txt`
  - Display a file with multiple lines in reverse order:
    - `tac students.txt`

---

## TAIL COMMAND (`tail`)

The `tail` command displays the last 10 lines of a file by default. It can also display a specific number of lines.

- **Usage**
  - Used to view the last part of a file without displaying all its contents.
  - By default, it displays the last 10 lines.
  - It is useful for checking recent information in log files.
  - The `-f` option allows you to monitor a file and see new lines as they are added.

- **Formula**
  - `tail filename`
  - `tail -n number filename`
  - `tail -f filename`

- **Examples**
  - Display the last 10 lines:
    - `tail notes.txt`
  - Display the last 5 lines:
    - `tail -n 5 notes.txt`
  - Display the last 3 lines:
    - `tail -n 3 students.txt`
  - Continuously monitor a file for new information:
    - `tail -f logfile.txt`

---

## TOUCH COMMAND (`touch`)

The `touch` command is used to create an empty file or update the timestamp of an existing file.

- **Usage**
  - Used to create new empty files.
  - It can create multiple files at once.
  - If a file already exists, it updates its timestamp.
  - It is useful when preparing files before adding content.

- **Formula**
  - `touch filename`
  - `touch file1 file2 file3`

- **Examples**
  - Create an empty file:
    - `touch notes.txt`
  - Create multiple files:
    - `touch file1.txt file2.txt file3.txt`
  - Update the timestamp of a file:
    - `touch existing.txt`
![touch](touch.png)

---

## TR COMMAND (`tr`)

The `tr` command is used to translate, replace, or delete characters from standard input.

- **Usage**
  - Used to convert lowercase letters into uppercase letters.
  - It can replace one character with another.
  - It can delete selected characters.
  - It is useful for making simple text changes.

- **Formula**
  - `command | tr 'set1' 'set2'`
  - `command | tr -d 'characters'`

- **Examples**
  - Convert lowercase letters to uppercase:
    - `echo "hello" | tr 'a-z' 'A-Z'`
  - Convert uppercase letters to lowercase:
    - `echo "HELLO" | tr 'A-Z' 'a-z'`
  - Replace a character:
    - `echo "Linux" | tr 'i' 'o'`
  - Delete numbers from text:
    - `echo "Room123" | tr -d '0-9'`

---

## TREE COMMAND (`tree`)

The `tree` command displays files and directories in a tree-like structure. It makes it easier to understand how directories are organized.

- **Usage**
  - Used to display directory structures.
  - It shows folders and files in a visual hierarchy.
  - The `-L` option limits the number of directory levels displayed.
  - It is useful when checking how files are organized.

- **Formula**
  - `tree`
  - `tree directory_name`
  - `tree -L number`

- **Examples**
  - Install tree:
    - `sudo apt install tree`
  - Display the current directory structure:
    - `tree`
  - Display a specific directory:
    - `tree Documents/`
  - Display only two directory levels:
    - `tree -L 2`

---

## SORT COMMAND (`sort`)

The `sort` command is used to arrange lines in a file in alphabetical or numerical order. By default, it sorts lines alphabetically.

- **Usage**
  - Used to organize lines of text in alphabetical or numerical order.
  - It is useful for organizing names, numbers, and information stored in text files.
  - The `-r` option sorts in reverse order, and the `-n` option sorts numbers correctly.
  - The `-u` option removes duplicate lines while sorting.

- **Formula**
  - `sort filename`
  - `sort -r filename`
  - `sort -n filename`
  - `sort -u filename`

- **Examples**
  - Sort lines alphabetically:
    - `sort names.txt`
  - Sort lines in reverse alphabetical order:
    - `sort -r names.txt`
  - Sort numbers in numerical order:
    - `sort -n numbers.txt`
  - Sort and save the result in another file:
    - `sort names.txt > sorted.txt`
  - Sort and remove duplicate lines:
    - `sort -u names.txt`

---

## WC COMMAND (`wc`)

The `wc` command is used to count the number of lines, words, and bytes in a file. It helps determine how much content a file contains.

- **Usage**
  - Used to count the amount of information inside a file.
  - It can count lines, words, characters, and bytes.
  - It is useful when you need to check the size or amount of text in a file.
  - Different options allow you to count only specific information, such as lines or words.

- **Formula**
  - `wc filename`
  - `wc -l filename`
  - `wc -w filename`
  - `wc -c filename`
  - `wc -m filename`

- **Examples**
  - Count lines, words, and bytes:
    - `wc notes.txt`
  - Count the number of lines:
    - `wc -l notes.txt`
  - Count the number of words:
    - `wc -w notes.txt`
  - Count the number of bytes:
    - `wc -c notes.txt`
  - Count the number of characters:
    - `wc -m notes.txt`
  - Count the number of lines in multiple files:
    - `wc -l file1.txt file2.txt`

---

## SORT COMMAND (`sort`)

The `sort` command is used to arrange lines of text in alphabetical, numerical, or reverse order.

- **Usage**
  - Used to arrange text in alphabetical order (A–Z).
  - The `-r` option sorts in reverse order (Z–A).
  - The `-n` option sorts numbers in numerical order.
  - The `-u` option removes duplicate lines while sorting.
  - The `-f` option ignores uppercase and lowercase differences.
  - It is useful when organizing and sorting information in files.

- **Formula**
  - `sort filename`
  - `sort -r filename`
  - `sort -n filename`
  - `sort -u filename`
  - `sort -f filename`
  - `sort -k 2 filename`

- **Examples**
  - Sort names alphabetically:
    - `sort names.txt`
  - Sort in reverse alphabetical order:
    - `sort -r names.txt`
  - Sort numbers numerically:
    - `sort -n numbers.txt`
  - Sort and remove duplicate lines:
    - `sort -u names.txt`
  - Sort without considering uppercase or lowercase:
    - `sort -f names.txt`
  - Sort based on the second field:
    - `sort -k 2 students.txt`
  - Save sorted output into another file:
    - `sort names.txt -o sorted.txt`

- **Using Pipe (`|`)**
  - Sort the output of another command:
    - `ls | sort`
  - Sort the contents of a file:
    - `cat names.txt | sort`
  - Sort numbers from a file:
    - `cat numbers.txt | sort -n`
  - Search for Linux and sort the matching lines:
    - `cat notes.txt | grep "Linux" | sort`
![sort](sort.png)

---
## QUICK COMMAND REFERENCE

| Command | Purpose |
|---|---|
| `git clone` | Download a GitHub repository |
| `git status` | Check repository status |
| `git add` | Stage changes |
| `git commit` | Save changes locally |
| `git push` | Upload changes to GitHub |
| `git pull` | Download updates from GitHub |
| `pandoc` | Convert documents between formats |
| `zip` | Compress files and directories |
| `unzip` | Extract ZIP archives |
| `pwd` | Display the current directory |
| `cd` | Change directories |
| `man` | Display command manuals |
| `apropos` | Search manual page descriptions |
| `echo` | Display text |
| `awk` | Process and extract text |
| `cat` | Display or combine file contents |
| `cp` | Copy files and directories |
| `cut` | Extract fields or characters |
| `grep` | Search for text |
| `head` | Display the beginning of a file |
| `ls` | List files and directories |
| `mkdir` | Create directories |
| `mv` | Move or rename files |
| `tac` | Display file contents in reverse order |
| `tail` | Display the end of a file |
| `touch` | Create an empty file |
| `tr` | Translate or replace characters |
| `tree` | Display directory structure |
| `sort` | Arrange lines alphabetically or numerically |
| `wc` | Count lines, words, characters, and bytes |
| `chmod` | Change file permissions |
| `nano` | Edit text files in the terminal |

---

## IMPORTANT THINGS TO REMEMBER

- `>` creates or overwrites a file.
- `>>` appends output without overwriting existing content.
- `|` sends the output of one command to another command.
- `*` matches zero or more characters.
- `?` matches exactly one character.
- `.` represents the current directory.
- `..` represents the parent directory.
- `~` represents the home directory.
- `chmod +x` gives a file executable permission.
- `./script.sh` runs a script from the current directory.
- `git add .` stages changed files.
- `git commit` saves changes locally.
- `git push` uploads committed changes to GitHub.
- `git pull` downloads the latest changes from GitHub.
- `man command` opens the manual page for a command.

---


**GitHub upload commands:**

```bash
git pull
git status
git add .
git commit -m "Added CIS-106 final exam study notes"
git push
```

**GitHub file link format:**

```text
https://github.com/shukhanosman/Final_Exam_Study_Notes/blob/main/finalNotes.md
```
