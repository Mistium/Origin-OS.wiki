# About

OSL functions are pieces of code that you append onto data or other functions to modify their output

for example 

"hello".len will not return "hello" anymore but instead it will return the integer 5

# Key Pressed Functions

## Code-Based Inputs:

Key detection is done using the following commands:

- `"key".pressed`: Returns true if a `"key"` is currently held down, otherwise returns false
   - Example: `"space".pressed`

- `"key".onpress`: Returns true on the same frame that a `"key"` is pressed, otherwise returns false
   - Example: `"a".onpress`

These commands allow you to create and interact with various UI elements and detect key presses within your graphical user interface or game. You can use these commands to design user interfaces and implement interactivity based on user input.

## Boolean Functions

- `.not` : Flips a boolean value.
  - `true.not` returns false because `not true` is false
  - `input_data.not` returns false if the input data is equal to true and returns true if the input data is not true

- `.contains("string")` : Checks if the input contains a specific string. It returns `true` if the input contains the specified string and `false` otherwise.

- `.istype("type")` : Checks if the input is of a specific data type. It returns `true` if the input matches the specified data type ("string," "integer," "boolean," "object," or "array"), and `false` otherwise.

- `.is(input)` : Compares two values for equality. It returns `true` if the input matches the value on which the function is called, and `false` otherwise. It's similar to using a double equals sign (`==`) for comparison.

- `.defined` : Checks whether the variable with the specified name has any data (is defined). It returns `true` if the variable is defined and `false` otherwise.

- `.matchregex("regex")` : returns a true or false based on whether or not the input string matches the input regex 

These functions and operators provide essential tools for performing various logical and data manipulation operations in programming, making it possible to work with different data types and conditions.

### Older Type Functions ( Replaced by ".istype()" )

- `.isnumber`
  - Checks if the input is a number (numeric value). It returns `true` if the input is a number and `false` otherwise.

- `.istext`
  - Checks if the input is text (a string). It returns `true` if the input is a string and `false` otherwise.

- `.isbool`
  - Checks if the input is a boolean value. It returns `true` if the input is a boolean and `false` otherwise.

---

## Image Functions

[Image Command](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-UI-Elements#image-manipulation:~:text=image%20%22url%22%20width_in_pixels)<br>
[Manipulate Images Through](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-UI-Elements#image-manipulation)
- `url.imageinfo("loaded")`
  - checks if the input value url of an image has been loaded or not

- `url.imageinfo("width")`
  - Returns the width of the inputed image if it is loaded

- `url.imageinfo("height")`
  - Returns the height of the inputed image if it is loaded

---

## String Functions

- `.type`
  - returns the data type of the input

- `.contents`
  - if the input is a variable name, it returns the value of that variable but if it isn't it just returns the input

- `.reverse`
  - the input in reverse (works on arrays and strings)

- `.index()`
  - Returns the index of a string inside another string
  - `"input".index("u")` returns 4 because `"u"` is the 4the character in `"input"`
  - `"input".index("np")` returns 2 because `"np"` starts at the 2nd character in `"input"`
  - `"input".index("daf")` returns 0 because `"daf"` is not contained in `"input"`

- `.replace(in1,in2)`
  - returns the input string with (string)in1 replaced with (string)in2

- `.regex("in1")`
  - matches the input string and returns an array of matches to the (string)in1 regular expression

- `.left(in1)`
  - gets (integer)in1 number of characters from the left of the input string

- `.right(in1)`
  - gets (integer)in1 number of characters from the right of the input string

---

## Number Functions

- `.abs` - Returns the absolute value of any input.
  - `1.abs` returns `1`.
  - `-1.abs` returns `1`.

- `.clamp(number-low, number-high)`
  - Clamps the input value between the specified "number-low" and "number-high" values.

- `.sqrt`
  - Returns the square root of the input

### Trigonometric Functions:

- `.sin`
  - Calculates the sine of the input.
- `.cos`
  - Calculates the cosine of the input.
- `.tan`
  - Calculates the tangent of the input.

### Rounding:

- `.round`
  - Rounds a number to the nearest whole number (integer).
- `.ceiling`
  - Rounds a number up to the nearest whole number (integer).
- `.floor`
  - Rounds a number down to the nearest whole number (integer).

### Arithmetic Operations:

- `.multiply(int)` : Multiplies a number by the specified integer.
  - Example: `2.5.multiply(2)` or `2.5.*(2)` returns `10`.

- `.divide(int)` : Divides a number by the specified integer.
  - Example: `10.divide(2)` or `10./(2)` returns `5`.

- `.add(int)` : Adds an integer to the number.
  - Example: `3.add(2)` or `3.+(2)` returns `5`.

- `.minus(int)` : Subtracts an integer from the number.
  - Example: `7.minus(2)` or `7.-(2)` returns `5`.

These commands and functions allow for basic arithmetic and mathematical operations, making it possible to perform various calculations and manipulations on numeric values within originOS applications.

### Other

- `.dist(,)` : finds the distance between two x y values
  - Example: `[10,5,10,0].dist()` returns 5
  - Or     : `[10,5].dist(10,0)` returns 5
  - Data in:`[x1,y1,x2,y2].dist()` or `[x1,y1].dist(x2,y2)`

- `.getcol` : gets the colour at an x,y
  - Example: `[100,50].getcol` returns the colour at x=100 y=50 within the current frame

- `.new("")` : creates some data with a specific type
  - `"Array"` : `"Array".new(5)` returns `["","","","",""]`
  - `"String"` : `"String".new(5)` returns `"     "` (a string with 5 characters)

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
  - `"lz_raw"` : Compresses the text with lz compression

- `.from("")` : converts data from different formats
  - `"binary"` : Converts inputs from binary to text
  - `"base64"` : Converts inputs from base64 to text
  - `"unicode"` : Converts inputs from unicode ids to characters
  - `"lz_raw"` : Decompresses input lz compressed text to plain text

## Array Functions
  - found [here](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Arrays)

## Input Functions
  - .ask - asks the user for text input (pauses os until the user enters a value)