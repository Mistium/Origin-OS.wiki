You can use quotation marks to allow for inputs that have spaces in them

Relative directories are where you can type the name of a folder that is inside the directory that you are inside. For example if you are inside of your user folder, you can type `cd Downloads` to go into the downloads folder

By default you are in your user folder
```js
// origin/(C) Users/[Username]
```

## `ls /path`
This command lists the files in the specified directory in the terminal.

Example:<br>
![Screenshot 2024-02-13 at 12 54 56](https://github.com/Mistium/Origin-OS/assets/92952823/a209adea-462b-4108-9099-666bf9795ffd)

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
![Screenshot 2024-02-13 at 12 56 51](https://github.com/Mistium/Origin-OS/assets/92952823/4b776a68-f803-4598-bea5-69d2402e1593)
