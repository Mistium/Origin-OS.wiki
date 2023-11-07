# About

OSL functions are pieces of code that you append onto data or other functions to modify their output

for example 

"hello".len will not return "hello" anymore but instead it will return the integer 5

## Boolean Functions

- `.not` - Flips a boolean value. If the input is `true`, it becomes `false`, and if it's `false`, it becomes `true`. For example, if you have `x = true`, then `x.not` would result in `false`.

- `.contains("string")` - Checks if the input contains a specific string. It returns `true` if the input contains the specified string and `false` otherwise.

- `.istype("type")` - Checks if the input is of a specific data type. It returns `true` if the input matches the specified data type ("string," "integer," "boolean," "object," or "array"), and `false` otherwise.

- `.is(input)` - Compares two values for equality. It returns `true` if the input matches the value on which the function is called, and `false` otherwise. It's similar to using a double equals sign (`==`) for comparison.

- `.defined` - Checks whether the variable with the specified name has any data (is defined). It returns `true` if the variable is defined and `false` otherwise.

- `.pressed` - Checks if a key is currently pressed. It returns `true` if the key is pressed and `false` otherwise.

- `.released` - This appears to be a negation of the `.pressed` function. If `.pressed` returns `true`, then `.released` would return `false`, and vice versa.

These functions and operators provide essential tools for performing various logical and data manipulation operations in programming, making it possible to work with different data types and conditions.

### Older Type Functions ( Replaced by ".istype()" )

- `.isnumber` - Checks if the input is a number (numeric value). It returns `true` if the input is a number and `false` otherwise.

- `.istext` - Checks if the input is text (a string). It returns `true` if the input is a string and `false` otherwise.

- `.isbool` - Checks if the input is a boolean value. It returns `true` if the input is a boolean and `false` otherwise.

## Image And Video Functions

- `url.imageinfo("loaded")` - checks if the input value url of an image has been loaded or not

- `url.imageinfo("width")` - Returns the width of the inputed image if it is loaded

- `url.imageinfo("height")` - Returns the height of the inputed image if it is loaded

### Video Functions

- `url` = any string of a video url

- `url.videoinfo("loaded")` - true or false if a video is loaded

- `url.videoinfo("duration")` - integer in seconds of the video length

- `url.videoinfo("width")` - integer in pixels of the video width

- `url.videoinfo("height")` - integer in pixels of the video height

- `url.videoinfo("current_time")` - integer in seconds of the current time through the video
