# About

OSL functions are pieces of code that you append onto data or other functions to modify their output

for example 

"hello".len will not return "hello" anymore but instead it will return the integer 5

## Key Pressed Functions

## Code-Based Inputs:

Key detection is done using the following commands:

1. `"space".pressed`:
   - Function: Returns whether the space key is currently down.
   - Example: `"space".pressed`

2. `"space".released`:
   - Function: Returns whether the space key is currently up.
   - Example: `"space".released`

3. `"space".onpress`:
   - Function: Returns true on the same frame that the space key is pressed.
   - Example: `"space".onpress`

These commands allow you to create and interact with various UI elements and detect key presses within your graphical user interface or game. You can use these commands to design user interfaces and implement interactivity based on user input.

## Boolean Functions

- `.not` - Flips a boolean value. If the input is `true`, it becomes `false`, and if it's `false`, it becomes `true`. For example, if you have `x = true`, then `x.not` would result in `false`.

- `.contains("string")` - Checks if the input contains a specific string. It returns `true` if the input contains the specified string and `false` otherwise.

- `.istype("type")` - Checks if the input is of a specific data type. It returns `true` if the input matches the specified data type ("string," "integer," "boolean," "object," or "array"), and `false` otherwise.

- `.is(input)` - Compares two values for equality. It returns `true` if the input matches the value on which the function is called, and `false` otherwise. It's similar to using a double equals sign (`==`) for comparison.

- `.defined` - Checks whether the variable with the specified name has any data (is defined). It returns `true` if the variable is defined and `false` otherwise.

These functions and operators provide essential tools for performing various logical and data manipulation operations in programming, making it possible to work with different data types and conditions.

### Older Type Functions ( Replaced by ".istype()" )

- `.isnumber` - Checks if the input is a number (numeric value). It returns `true` if the input is a number and `false` otherwise.

- `.istext` - Checks if the input is text (a string). It returns `true` if the input is a string and `false` otherwise.

- `.isbool` - Checks if the input is a boolean value. It returns `true` if the input is a boolean and `false` otherwise.

---

## Image Functions

[Image Commands Can be Found Here](https://github.com/Mistium/Origin-OS/wiki/OSL-UI-Elements#main-ui-elements)
- `url.imageinfo("loaded")` - checks if the input value url of an image has been loaded or not

- `url.imageinfo("width")` - Returns the width of the inputed image if it is loaded

- `url.imageinfo("height")` - Returns the height of the inputed image if it is loaded

---

## Video Functions
[Video Commands Can be Found Here](https://github.com/Mistium/Origin-OS/wiki/OSL-UI-Elements#video-player)

- `url` = any string of a video url

- `url.videoinfo("loaded")` - true or false if a video is loaded

- `url.videoinfo("duration")` - integer in seconds of the video length

- `url.videoinfo("width")` - integer in pixels of the video width

- `url.videoinfo("height")` - integer in pixels of the video height

- `url.videoinfo("current_time")` - integer in seconds of the current time through the video

---

## String Functions

- `.type` - returns the data type of the input

- `.contents` - if the input is a variable name, it returns the value of that variable but if it isn't it just returns the input

- `.reverse` - the input in reverse (works on arrays and strings)

- `.index` - returns the first index of a string in another string

- `.replace(in1,in2)` - returns the input string with in1 replaced with in2

- `.regex(in1)` - matches the input string and returns an array of matches to the in1 regular expression

- `.left(in1)` - gets in1 number of characters from the left of the input string

- `.right(in1)` - gets in1 number of characters from the right of the input string

---

## Number Functions

- `.abs` - Returns the absolute value of any input.
  - Examples:
    - `1.abs` returns `1`.
    - `-1.abs` returns `1`.

- `.clamp(number-low, number-high)`
  - Clamps the input value between the specified "number-low" and "number-high" values.

- `.sqrt` - Returns the square root of the input

### Trigonometric Functions:

- `.sin` - Calculates the sine of the input.
- `.cos` - Calculates the cosine of the input.
- `.tan` - Calculates the tangent of the input.

### Rounding:

- `.round` - Rounds a number to the nearest whole number (integer).
- `.ceiling` - Rounds a number up to the nearest whole number (integer).
- `.floor` - Rounds a number down to the nearest whole number (integer).

### Arithmetic Operations:

- `.multiply(int)` - Multiplies a number by the specified integer.
  - Example: `2.5.multiply(2)` or `2.5.*(2)` returns `10`.

- `.divide(int)`   - Divides a number by the specified integer.
  - Example: `10.divide(2)` or `10./(2)` returns `5`.

- `.add(int)`      - Adds an integer to the number.
  - Example: `3.add(2)` or `3.+(2)` returns `5`.

- `.minus(int)`    - Subtracts an integer from the number.
  - Example: `7.minus(2)` or `7.-(2)` returns `5`.

These commands and functions allow for basic arithmetic and mathematical operations, making it possible to perform various calculations and manipulations on numeric values within OriginOS applications.

### Other

- `.dist(,)` : finds the distance between two x y values
  - Example: `[10,5,10,0].dist()` returns 5
  - Or     : `[10,5].dist(10,0)` returns 5
  - Data in:`[x1,y1,x2,y2].dist()` or `[x1,y1].dist(x2,y2)`

## Convert Functions

- `.to("")` : converts data to different formats
  - `"upper"` : example "APPLES ARE GREAT"
  - `"lower"` : example "apples are great"
  - `"title"` : example "Apples Are Great"
  - `"mixed"` : example "ApPlEs aRe gReAt"
  - `"binary"` : Converts inputs from text to binary
  - `"base64"` : Converts inputs from text to base64
  - `"unicode"` : Converts inputs from single characters to unicode ids
  - `"md5"` : Hashes the input to md5

- `.from("")` : converts data from different formats
  - `"binary"` : Converts inputs from binary to text
  - `"base64"` : Converts inputs from base64 to text
  - `"unicode"` : Converts inputs from unicode ids to characters

## Array Functions
  - Found [here](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Arrays)