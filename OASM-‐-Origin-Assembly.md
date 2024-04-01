# The fastest turbowarp based programming language

# v5 interpreter (6.7kb, 251 blocks)

[download v5](https://github.com/Mistium/Origin-OS/raw/main/VersionsSource/Systems/OASM%20Interpreterv5.sb3)

```totv int``` - define the number of variables to be used in the script (run first)

## variables

```setv index1 data``` - set the variable at the index `int`

```svto index1 index2``` - copies the data at index2 into index1

```chav index1 index2``` - set index1 to index1 + index2

```subv index1 index2``` - set index1 to index1 - index2

```mulv index1 index2``` - set index1 to index1 * index2

```divv index1 index2``` - set index1 to index1 / index2

## jumps

```labl name``` - creates a label that can be jumped to

```jump line/label_name``` - always jump to a line no matter what

```gthn index1 index2 line/label_name``` if the data in the var at index1 is greater than the data in the var at index2, jump to line

```lthn index1 index2 line/label_name``` if the data in the var at index1 is less than the data in the var at index2, jump to line

```equl index1 index2 line/label_name``` if the data in the var at index1 is equal to the data in the var at index2, jump to line

```ngth index1 index2 line/label_name``` if the data in the var at index1 is not greater than the data in the var at index2, jump to line (equivalent to less than or equal)

```nlth index1 index2 line/label_name``` if the data in the var at index1 is not less than the data in the var at index2, jump to line (equivalent to greater than or equal)

## rendering

```pend``` - places the pen on the canvas

```penu``` - lifts the pen from the canvas

```pene``` - clears the canvas

```penc index1``` - sets the pen colour to a variable index (supports hex codes)

```pens index1``` - sets the pen size to a variable index

```setx index1``` - makes the pen go to a x position at a variable index

```sety index1``` - makes the pen go to a y position at a variable index

```setp index1 index2``` - set position (makes the pen go to a x,y position)

## input

```getd mousepos index1 index2``` - puts the mousex and mousey into index1 and index2 respectively

```getd mouseclick index1``` - puts whether the mouse left button is down into index 1 (value of 1 if mouse down, value of 0 if mouse up)

```getd key_a index1``` - puts whether the a key is pressed into index1 (value of 1 if key pressed, value of 0 if key not pressed)<br>
^^ this works with any key

## output

```prnt index``` - print the data in a variable to console

# v4 interpreter - (4.8kb, 168 blocks)
[download v4](https://github.com/Mistium/Origin-OS/raw/main/VersionsSource/Systems/OASM%20Interpreterv4.sb3)
// v4 contains an oasm compiler that allows you to compile the oasm separately to remove a lot of processing time from each oasm function call

```totv int``` - define the number of variables to be used in the script (run first)

## variables

```setv index1 data``` - set the variable at the index `int`

```chav index1 index2``` - set index1 to index1 + index2

```subv index1 index2``` - set index1 to index1 - index2

```mulv index1 index2``` - set index1 to index1 * index2

```divv index1 index2``` - set index1 to index1 / index2

## jumps
```jump line``` - always jump to a line no matter what

```gthn index1 index2 line``` if the data in the var at index1 is greater than the data in the var at index2, jump to line

```lthn index1 index2 line``` if the data in the var at index1 is less than the data in the var at index2, jump to line

```equl index1 index2 line``` if the data in the var at index1 is equal to the data in the var at index2, jump to line

```ngth index1 index2 line``` if the data in the var at index1 is not greater than the data in the var at index2, jump to line (equivalent to less than or equal)

```nlth index1 index2 line``` if the data in the var at index1 is not less than the data in the var at index2, jump to line (equivalent to greater than or equal)

```prnt index``` - print the data in a variable to console

[download v3](https://github.com/Mistium/Origin-OS/raw/main/VersionsSource/Systems/OASM%20Interpreterv3.sb3)

[download v2](https://github.com/Mistium/Origin-OS/raw/main/VersionsSource/Systems/OASM%20Interpreterv2.sb3)