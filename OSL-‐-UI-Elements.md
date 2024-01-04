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

- `square px-width px-height border_weight 0 invisible?` 
  - Function: draws a rectangle centered on the draw cursor

- `icon "icon-name"/"raw-icon-data" size`
  - Function: draws an icon centered on the draw cursor<br>
  - Example Of Icon Render:<br>
    <img src=https://github.com/Mistium/Origin-OS/assets/92952823/bfd3b5ee-7a7c-4812-a0c9-3357b9ad5137>

- `text "text-to-draw" size`
  - Function: Renders text at the draw cursor with a size<br>
  - Example Of Text Render:<br>
    <img src=https://github.com/Mistium/Origin-OS/assets/92952823/6048f993-3552-48c2-aef4-d23d0d7c45ab>

- `text "fileurl" "setfont"`
  - Function: Sets the font of all subsequent text to a specific text file in the system

- `image "url" width_in_pixels`
  - Function: Renders an image from the web or from a data uri with a specified width

All of the above set the `clicked` and `touching_mouse` and `onclick` variables

- `toggle`
   - Parameters: id, size
   - Function: Draws a toggle switch.
   - Example: `toggle notificationToggle 10`

- `slider`
   - Parameters: width, height, id
   - Function: Draws a slider.
   - Example: `slider 200 20 volumeSlider`

- `bar`:
   - Parameters: width, height, rounding, percent (0-1)
   - Function: Draws a progress bar.
   - Example: `bar 300 10 5 0.75`

5. **input_id**:
   - Function: Sets data for an input element.
   - Example: `input_identifier = set-data`
### originOS v4.4.2 and above

- `triangle point1_x point1_y point2_x point2_y point3_x point3_y border_weight`

^^ the triangle element is not clickable

---

## Other Ui

- `input px-width px-height "input_id" "default_text" border_weight text_colour`
  - "Input_id" is the identifier for the input, for example if you have a input with the id of `"test"` you would get the value of the text inside it with the variable "input_test" and you could set the text inside the input with `input_test = "string"`
  - "Default_text" is the text that is shown when the user doesn't have the input selected and the input's value is null
  - "Text_colour" is the colour of the text inside the input
  - Example: `input 300 20 "test" "type here!" 10 #fff`

- `hitbox width height checkx checky` - This command acts like a hidden square.
  - You can check the "collided" variable for if checkx and checky are inside the hitbox.
  - `hitbox "hide"` and `hitbox "show"` allow you to show all the hitboxes being rendered in a window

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
