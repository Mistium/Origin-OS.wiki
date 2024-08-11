## OTS Variables Documentation

### Introduction

OTS is now a full-fledged language that allows for scripts to be run through the terminal. One of the key features of any programming language is the ability to use variables. This document will guide you through the use of variables in OTS, including how to define, manipulate, and utilize them in your scripts.

### Defining Variables

You can define a new variable in OTS using the `=` symbol. The syntax is as follows:

```ots
varname = value
```

#### Example:

```ots
greeting = hello world
```

In this example, the variable `greeting` is assigned the value `hello world`.

### Redirecting Output to Variables

You can redirect the output of any terminal command into a variable using the `>>` symbol. This is useful for capturing the output of commands and storing them in variables for later use.

#### Example:

```ots
ls >> home
```

This command sets/creates the variable `home` with the value of the output of the `ls` command, which lists the contents of the current directory.

### Calling Variables

You can call a variable in OTS using the `$` symbol. This allows you to use the value stored in the variable in your commands or scripts.

#### Example:

```ots
ls >> home
echo $home
```

In this example, the output of the `ls` command is stored in the `home` variable, and then `echo $home` prints the contents of the `home` variable, which would produce the same output as a normal `ls` command.

### Additional Examples

#### Example 1: Combining Commands and Variables

```ots
# Define a variable with a simple string
message = Hello, OTS!

# Print the message variable
echo $message
```

Output:
```
Hello, OTS!
```

#### Example 2: Storing and Using Command Output

```ots
# Capture the output of the 'pwd' command (prints the current directory) into a variable
pwd >> current_dir

# Print the current directory stored in the variable
echo $current_dir
```

Output:
```
Origin/(C) Users/Username
```

#### Example 3: Using Variables in File Operations

```ots
# List all files in the current directory and store in a variable
ls >> files

# Print the list of files stored in the variable
echo $files
```

Output (example):
```
file1.txt
file2.txt
directory1
directory2
```

#### Example 4: Combining Variables

```ots
# Define two variables
first_name = John
last_name = Doe

# Combine variables to form a full name
full_name = $first_name $last_name

# Print the full name
echo $full_name
```

Output:
```
John Doe
```

### Conclusion

Variables in OTS provide a powerful way to store and manipulate data, making your scripts more dynamic and flexible. By using the `=`, `>>`, and `$` symbols, you can easily define, capture, and utilize variables in your terminal commands and scripts. Experiment with these features to enhance your OTS scripting capabilities!

## All commands

You can use quotation marks to allow for inputs that have spaces in them

Relative directories are where you can type the name of a folder that is inside the directory that you are inside. For example if you are inside of your user folder, you can type `cd Downloads` to go into the downloads folder

By default you are in your user folder
```js
// origin/(C) Users/[Username]
```

# Files

Sure, here's the revised version:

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

# App System

```txt
app install [name]
// instals an app from https://github.com/Mistium/apps


app uninstall [name]
// deletes an app from your applications folder
```

# Data

## wget name.extension url
Installs a file from the internet

Installing 2048 looks like this
```txt
wget 2048.osl https://raw.githubusercontent.com/Mistium/Origin-OS/main/OSL%20Programs/apps/games/2048.osl
```
![Screenshot 2024-02-13 at 14 08 31](https://github.com/Mistium/Origin-OS/assets/92952823/91c86796-8e64-4efe-8b54-cbf837292886)

## htop
Returns a list of processes and how long they take to render in milliseconds
```
The system returns an app list
```
![Screenshot 2024-02-13 at 12 57 54](https://github.com/Mistium/Origin-OS/assets/92952823/0f69c510-2466-4c08-a80e-9c5a0e163e2c)

## echo
Returns the data you give it back to you

![Screenshot 2024-02-13 at 13 05 09](https://github.com/Mistium/Origin-OS/assets/92952823/b1c8d98f-8384-43ef-ac5e-17053b3ae026)

## Upload
Allows you to upload files from your computer into originOS

## Messaging

### `msg - [username]` and `msg [message]`

These commands are used to send messages to other users in the system.

### `msg - [username]`

This command is used to select a user to send a message to. Replace `[username]` with the username of the recipient. The script checks if the username exists and is not "origin.System". If the username is valid, it prepares to send a message to the selected users. If the username is "origin.System", it returns an error message "Cannot send to origin.System".

Example:

```bash
msg - Mist
msg - ["Mist","Mist2"]
```

This command prepares to send a message to the user "john_doe".

### `msg [user,user]`

This command is used to send a message to the user(s) selected with the `msg - [username]` command. Replace `[message]` with the message you want to send. The script loops through the list of selected users and sends the message to each of them. If no users have been selected, it returns an error message "Run 'msg - ['username']' first".

Example:

```bash
msg "Hello, how are you?"
```

This command sends the message "Hello, how are you?" to the previously selected user(s).

# Get

## get network
```
returns an integer of how many network requests are currently in execution
collect the value in osl using the "data" variable
```
## get logs
```
returns an array of system logs
collect the value in osl using the "data" variable
```
## get filepaths
```
returns an array of every file path in the system
collect the value in osl using the "data" variable
```
## get windowpositions
```
returns an array of the window positions
collect the value in osl using the "data" variable

example:
[
  "-1,0", // the window is snapped horizontally left and vertically middle
  "1,1", // the window is snapped horizontally right and vertically top
  "" // the window is not snapped
]
```
## get packetlist
```
returns an array of all packets sent to and from your device
collect the value in osl using the "data" variable

example:
[
  "{\"timestamp\":1708477125284,\"payload\":\"Upload_Files\",\"recipient\":\"origin.System\",\"network_identifier\":\"Quick_Settings\"}",
  "{\"timestamp\":1708476833098,\"payload\":[160347,25000000,0.00641388],\"source\":\"origin.System\"}", // from origin.System
]
```
## get heapinf
```
returns the info about the js heap (is not accessible using "data")
```
## get mediadevices
```
returns an object of your current media devices
collect the value in osl using the "data" variable

example:
{
  "inputDevices": [
    "Default - AirPods",
    "AirPods",
    "Mist's iphoneXS Microphone",
    "MacBook Pro Microphone (Built-in)",
    "Immersed (Virtual)",
    "Meta Quest Remote Desktop Audio (Virtual)",
    "Virtual Desktop Mic (Virtual)",
    "Virtual Desktop Speakers (Virtual)"
  ],
  "outputDevices": [
    "Default - AirPods",
    "AirPods",
    "MacBook Pro Speakers (Built-in)",
    "Immersed (Virtual)",
    "Meta Quest Remote Desktop Audio (Virtual)",
    "Virtual Desktop Mic (Virtual)",
    "Virtual Desktop Speakers (Virtual)"
  ]
}
```
# Flags

## Flags donotdisturb

```
flags donotdisturb set true
flags donotdisturb set false

flags donotdisturb get
(Sets osl variable "data" to the state of donotdisturb)
```

## Flags allowjs

```
flags allowjs true
flags allowjs false

enables and disables the use of the eval function in all of osl
```

# System

## kill app_name
Force closes an application

## connect
Reconnects to the networking system

## exit
Closes the window

## clear
Sets the osl variable "terminal" to `[]`

## Info
Gives the user data about their current origin version and runtime

![Screenshot 2024-02-13 at 13 03 17](https://github.com/Mistium/Origin-OS/assets/92952823/7f8d61bc-0f27-448c-9ff0-d8bbfe34f672)

## Shutdown
Reboots the OS and uploads your files

# Legacy
## -get.windows
Returns a list of window names, ids, frame times and errors (in that order)

### Use in osl

```
terminal "-get.windows"

log windows_names
// A variable called windows_names is logged

log windows-ids
// A variable called windows_ids is logged

log windows_drawtimes
// A variable called windows_drawtimes is logged
```

![Screenshot 2024-02-13 at 12 58 32](https://github.com/Mistium/Origin-OS/assets/92952823/f8d9ea4c-36d4-454b-b604-9b0fc07b5c44)

## System wallpapermode

Sets the wallpaper display mode
```
system wallpapermode stretch
system wallpapermode fill
system wallpapermode fit
```

## System wallpaper

Sets the wallpaper through a url
```
system wallpaper url
```

## System scrollspeed

Sets the scrolling multiplier (default 1)
```
// Reset scroll direction
system scrollspeed 1

// Inverted scroll direction
system scrollspeed -1
```

## System uploadfiles

Uploads your files to the origin server

## System sound

Sets the wallpaper display mode
```
system sound get volume
// Set the osl "return" variable to the system volume from 0-100

system sound set volume
// Set the system volume from 0-100
```

## System runtime

```
system runtime fps_limit 1-250
// Sets the maximum fps of the system

system runtime interpolate true/false
// Sets whether to use interpolation or not
```

## System display

```
system display reset
// Resets all display effects

system display refresh
// Clears the screen cache

system display pixelated true/false
// Changes the screen mode. Most effective when the render resolution is low

system display get effect
// Sets the variable "return" to the effect data

system display set effect value
// Sets the canvas display effect to a value

Effects list:

blur
constrast
saturation
colour_shift
brightness
invert
sepia
scale_x
scale_y
skew_x
skew_y
offset_x
offset_y
rotation
```

## System windows
```
system windows close app_name
// force quits an app

system windows add app_name
// opens an app
```

# Font

## font viewall
Grabs a list of all installable fonts

![Screenshot 2024-02-13 at 14 02 42](https://github.com/Mistium/Origin-OS/assets/92952823/df0492c3-a9e5-485b-a0f3-9a389dd4612d)

## font install name
Installs a specific font to your device

![Screenshot 2024-02-13 at 14 03 28](https://github.com/Mistium/Origin-OS/assets/92952823/10dfb820-9350-4ab1-9770-28db0d64e77a)

## font cleardata
clears your loaded character set

## font use name
Applies a specific font to your loaded character set

```
Below I typed "font use cursed"

Terminal returned "Loaded Font Successfully"
```
![Screenshot 2024-02-13 at 14 05 01](https://github.com/Mistium/Origin-OS/assets/92952823/eef9fbb4-a941-475e-bf53-80ee2b7664ac)

## font viewinstalled
Returns a list of all the fonts you have installed

![Screenshot 2024-02-13 at 14 06 23](https://github.com/Mistium/Origin-OS/assets/92952823/747f8141-4d92-4002-9e8f-0d1641048965)
