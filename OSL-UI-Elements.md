# About

OSL uses ui commands to draw images, rectangles, icons and wayyyy more.

These are the backbone of your application gui

UI is rendered once every frame.
This is non negotiable with the system

? means the input is a boolean

## Icon Info

Icons are pulled from files. Use the file name 

of a icon on the computer to render it or just plain

icon data.

---

## Colour Commands

`colour #hexcode`

`c #hexcode`

sets the current colour of any subsequent ui

### Colour Info

OSL uses hexadecimal colours in most of it's system however,
single value rgb colours are supported too.

Example hex codes:
`#fff`
`#ffffff`

---

## Main Ui Elements

- `square px-width px-height outline-px-width filled invisible?` - draws a rectangle centered on the draw cursor

- `icon "icon-name"/"raw-icon-data" size` - draws an icon centered on the draw cursor

- `text "text-to-draw" size` - Renders text at the draw cursor with a size

- `text "fileurl" "setfont"` - Sets the font of all subsequent text to a specific text file in the system

- `image "url" width_in_pixels` - Renders an image from the web or from a data uri with a specified width

All of the above set the `clicked` and `touching_mouse` variables


---

## Other Ui

- `hitbox width height checkx checky` - This command acts like a hidden square.

You can check the "collided" variable for if checkx and checky are inside the hitbox.

`hitbox "hide"` and `hitbox "show"` allow you to show all the hitboxes being rendered in a window

---

## Pen

The pen draws a line behind the draw cursor

- `pen "down"/"up"` - lifts or lowers the pen

- `pen "size" pen-size` - Sets the size of the pen

## Image Manipulation

In versions of originOS 4.2.7 and upwards you can manipulate how images are displayed using commands to change their direction, and stretched width and height

### Stretch
- `stretch "x" 100` - (sets the width of the image to its normal width)

- `stretch "y" 50` - (sets the height of the image to half it's normal height)

You can access the current x stretch and y stretch using the variables "x_stretch" and "y_stretch"

### Rotate
- `direction 90` - (points right)

- `direction -45` - (points top left)

- `turnleft 10` - (changes direction by 10 degrees counterclockwise)

- `turnright 20` - (changes direction by 20 degrees clockwise)

You can access the current rotation using the variable "direction"

## Video Player

[Functions to interact with videos are here (grab video height, duration and much more)](https://github.com/Mistium/Origin-OS/wiki/OSL-Functions#video-functions)

### Video Commands

The video player is useful for.. well videos

- `video "clearall"` - Deletes all loaded videos from ram

- `video url "clear"` - Deletes a specific video from ram

- `video url "play"` - Plays a speicifc video (works between applications)

- `video url "pause"` - Pauses a specific video (works between applications)

- `video url width title subtext icon` - Renders a video with the video player ui

### Now Playing

Title, Subtext and Icon are the variables used with the nowplaying system to allow other apps to access current media

Title is a string of the name of the song or video
Subtext is a string of some extra info
Icon is a url, pointing to a png

Applications can access now playing using the global variables [here]()