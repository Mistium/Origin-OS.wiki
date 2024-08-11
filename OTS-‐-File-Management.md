You can use quotation marks to allow for inputs that have spaces in them

Relative directories are where you can type the name of a folder that is inside the directory that you are inside. For example if you are inside of your user folder, you can type `cd Downloads` to go into the downloads folder

By default you are in your user folder
```js
// origin/(C) Users/[Username]
```

## `ls /path`
This command lists the files in the specified directory in the terminal.

Example:<br>
![Screenshot 2024-08-11 at 15 48 15](https://github.com/user-attachments/assets/917094f3-360d-4986-bb7d-b771990edd1d)

You can use `ls` without any arguments to list all files in the current working directory. Alternatively, you can specify a path to list files in a different directory. For example:

```bash
ls /Downloads
```

This command will list all files in the "Downloads" directory.
## la

La is like ls except it lists every file in your system, this can be very useful for finding files that have become inaccessable to the user.

## cd /path
Sets the working directory of the terminal system

Here I set the path to the system drive
```
cd "/(A) System"
```

Examples:
```
cd "/(A) System"
// Goes to a specific path

cd "My Folder"
// going into a folder called "My Folder"

cd Downloads
// goes to a relative directory
```

## pwd
Returns the working directory of the terminal system
```
The system returns the current directory
```
![Screenshot 2024-08-11 at 15 48 43](https://github.com/user-attachments/assets/7638582b-6c1f-4403-84b0-c72412ebc065)

## cat

Concatenates a specified file to the terminal

![Screenshot 2024-08-11 at 15 47 41](https://github.com/user-attachments/assets/afe271f6-fd7f-4147-aece-4b6849e0d9dc)
