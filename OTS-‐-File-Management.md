## Terminal Commands Documentation

### Navigating the Terminal

By default, you are in your user folder:

```plaintext
origin/(C) Users/[Username]
```

### `ls /path`
This command lists the files in the specified directory in the terminal. You can use `ls` without any arguments to list all files in the current working directory. Alternatively, you can specify a path to list files in a different directory. For example:

```bash
ls /Downloads
```
This command will list all files in the "Downloads" directory.

#### Example:
```bash
ls
# Lists all files in the current working directory
ls /Documents
# Lists all files in the "Documents" directory
```

### `la`
`la` is similar to `ls` but it lists every file in your system, which can be very useful for finding files that have become inaccessible to the user.

#### Example:
```bash
la
# Lists all files in the system
```

### `cd /path`
Sets the working directory of the terminal system.

#### Example:
```bash
cd "/(A) System"
# Goes to a specific path

cd "My Folder"
# Goes into a folder called "My Folder"

cd Downloads
# Goes to a relative directory
```

### `pwd`
Returns the working directory of the terminal system.

#### Example:
```bash
pwd
# Returns the current directory
```

### `cat`
Concatenates a specified file to the terminal.

#### Example:
```bash
cat filename.txt
# Displays the contents of filename.txt

cat "My Document.docx"
# Displays the contents of "My Document.docx"
```

### `rm`
Deletes a specified file immediately.

#### Example:
```bash
rm filename.txt
# Deletes filename.txt

rm 1234
# Deletes the file with the ID 1234
```

### Practical Examples

#### Listing Files
To list all files in the "Downloads" directory:

```bash
ls /Downloads
```

#### Changing Directories
To navigate to the "Documents" directory from your user folder:

```bash
cd Documents
```

To navigate to a directory named "Projects" within "Documents":

```bash
cd Documents/Projects
```

#### Viewing the Current Directory
To see your current working directory:

```bash
pwd
```

#### Viewing File Contents
To display the contents of a text file named "notes.txt":

```bash
cat notes.txt
```

#### Deleting Files
To delete a file named "old_file.txt":

```bash
rm old_file.txt
```

To delete a file using its ID, for instance, ID 5678:

```bash
rm 5678
```