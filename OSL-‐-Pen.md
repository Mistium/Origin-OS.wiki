Part of the Series on [[Origin-Scripting-Language|OSL]]

# draw lines

pen “down”

pen “up”

# modify the line being drawn

pen “size” int

pen “opacity” 0-100

pen "brightness" 0-100

# render lines with osl

## Basic line
```js
c #fff
pen "size" 3
// setup the colour and size of the line
goto 0 0
line 50 0 -50 -50
// draws a line centered on 0 0 from 50,0 to -50,-50
import "win-buttons"
// import the system window buttons
```
![Screenshot 2024-06-12 at 14 11 59](https://github.com/Mistium/Origin-OS/assets/92952823/eb85a230-6307-4edc-8604-d6ca34a9d64e)

## Dotted Line
```js
c #fff
pen "size" 3
// setup the colour and size of the dotted line
goto 0 0
dots -100 -100 100 100 30
// draws a line made of 30 dots from -100,-100 to 100,100
import "win-buttons"
// import the system window buttons
```
![Screenshot 2024-06-12 at 14 12 47](https://github.com/Mistium/Origin-OS/assets/92952823/b266c1c5-3b76-4de3-b979-1e87cdebcbac)

## Striped Line
```js
c #fff
pen "size" 3
// setup the colour and size of the striped line
goto 0 0
stripe -100 100 100 -100 10 5
// draws a line made of 10 segments from -100,100 to 100,-100 and a distance between each segment of 5
import "win-buttons"
// import the system window buttons
```
![Screenshot 2024-06-12 at 14 10 01](https://github.com/Mistium/Origin-OS/assets/92952823/9dc9b7d2-adda-478b-9a31-3fbc80323e45)
