# About OSL Methods

OSL methods are pieces of code that you append onto data or other methods to modify their output.

For example, `"hello".len` will not return "hello" anymore but instead, it will return the integer 5.

# Key Pressed Methods

## Code-Based Inputs:

Key detection is done using the following commands:

- `"key".pressed`: Returns true if a `"key"` is currently held down, otherwise returns false.
   - **Example:** `"space".pressed` - Returns `true` if the space key is currently held down.

- `"key".onpress`: Returns true on the same frame that a `"key"` is pressed, otherwise returns false.
   - **Example:** `"a".onpress` - Returns `true` on the frame the 'a' key is pressed.

These commands allow you to create and interact with various UI elements and detect key presses within your graphical user interface or game. You can use these commands to design user interfaces and implement interactivity based on user input.

```lua
// Example: Detecting if the space key is pressed
if "space".pressed (
    // Your code here for when the space key is pressed
)
```

```lua
// Example: Detecting when the 'a' key is pressed
if "a".onpress (
    // Your code here for when the 'a' key is pressed
)
```

## Boolean Methods

- `.not` : Flips a boolean value.
  - `true.not` returns `false` because `not true` is `false`.
  - `input_data.not` returns `false` if the input data is equal to `true` and returns `true` if the input data is not `true`.

```lua
// Example: Flipping a boolean value
isTrue = false
flippedValue = isTrue.not
// flippedValue is now true
```

- `.contains("string")` : Checks if the input contains a specific string. It returns `true` if the input contains the specified string and `false` otherwise.
  - **Example:** `"apple".contains("p")` - Returns `true` because "apple" contains the letter 'p'.

```lua
// Example: Checking if a string contains a specific character
containsP = "apple".contains("p")
// containsP is true
```

- `.istype("type")` : Checks if the input is of a specific data type. It returns `true` if the input matches the specified data type ("string," "integer," "boolean," "object," or "array"), and `false` otherwise.
  - **Example:** `"hello".istype("string")` - Returns `true` as "hello" is a string.

```lua
// Example: Checking if a variable is of a specific type
myVar = "Hello World"
isString = myVar.istype("string")
// isString is true
```

- `.is(input)` : Compares two values for equality. It returns `true` if the input matches the value on which the function is called, and `false` otherwise. It's similar to using a double equals sign (`==`) for comparison.
  - **Example:** `"apple".is("orange")` - Returns `false` as "apple" is not equal to "orange".

```lua
// Example: Comparing two values for equality
isEqual = "apple".is("apple")
// isEqual is true
```

- `.defined` : Checks whether the variable with the specified name has any data (is defined). It returns `true` if the variable is defined and `false` otherwise.
  - **Example:** `myVar = "Hello World"; myVar.defined` - Returns `true` as the variable `myVar` is defined.

```lua
// Example: Checking if a variable is defined
myVar = "Hello World"
isDefined = myVar.defined
// isDefined is true
```

- `.matchregex("regex")` : Returns true or false based on whether the input string matches the input regex.
  - **Example:** `"123".matchregex("/\\d+/")` - Returns `true` because "123" is a sequence of digits.

```lua
// Example: Matching a string against a regular expression
matchesRegex = "hello123".matchregex("/\\d+/")
// matchesRegex is true
```

These functions and operators provide essential tools for performing various logical and data manipulation operations in programming, making it possible to work with different data types and conditions.

### Older Type Functions ( Replaced by ".istype()" )

- `.isnumber` : Checks if the input is a number (numeric value). It returns `true` if the input is a number and `false` otherwise.
  - **Example:** `42.isnumber` - Returns `true` as 42 is a number.

```lua
// Example: Checking if a value is a number
isNumber = 42.isnumber
// isNumber is true
```

- `.istext` : Checks if the input is text (a string). It returns `true` if the input is a string and `false` otherwise.
  - **Example:** `"hello".istext` - Returns `true` as "hello" is a string.

```lua
// Example: Checking if a value is text
isText = "hello".istext
// isText is true
```

- `.isbool` : Checks if the input is a boolean value. It returns `true` if the input is a boolean and `false` otherwise.
  - **Example:** `true.isbool` - Returns `true` as true is a boolean value.

```lua
// Example: Checking if a value is a boolean
isBoolean = true.isbool
// isBoolean is true
```

## Image Functions

- `url.imageinfo("loaded")` : Checks if the input value URL of an image has been loaded or not.
  - **Example:** `"https://example.com/image.jpg".imageinfo("loaded")` - Returns `true` if the image is loaded.

```lua
// Example: Checking if an image is loaded
isLoaded = "https://example.com/image.jpg".imageinfo("loaded")
// isLoaded is true
```

- `url.imageinfo("width")` : Returns the width of the inputed image if it is loaded.
  - **Example:** `"https://example.com/image.jpg".imageinfo("width")` - Returns the width of the loaded image.

```lua
// Example: Getting the width of an image
imageWidth = "https://example.com/image.jpg".imageinfo("width")
// imageWidth contains the width of the image
```

- `url.imageinfo("height")` : Returns the height of the inputed image if it is loaded.
  - **Example:** `"https://example.com/image.jpg".imageinfo("height")` - Returns the height of the loaded image.

```lua
// Example: Getting the height of an image
imageHeight = "https://example.com/image.jpg".imageinfo("height")
// imageHeight contains the height of the image
```

## String Methods

- `.type` : Returns the data type of the input.
  - **Example:** `"hello".type` - Returns `"string"`.

```lua
// Example: Getting the data type of a value
dataType = "hello".type
// dataType contains "string"
```

- `.contents` : If the input is a variable name, it returns the value of that variable, but if it isn't, it just returns the input.
  - **Example:** `"myVar".contents` - Returns the value of the variable `myVar`.
  - **Example:** `1.contents` - Returns the value of the variable at index `1`. (requires originOS v4.6.4 or later)

```lua
// Example: Getting the contents of a variable
myVar = "Hello World"
contents = "myVar".contents
// contents contains "Hello World"
```

- `.reverse` : Returns the input in reverse (works on arrays and strings).
  - **Example:** `"hello".reverse` - Returns `"olleh"`.

```lua
// Example: Reversing a string
reversedString = "hello".reverse
// reversedString contains "olleh"
```

- `.index()` : Returns the index of a string inside another string.
  - **Example:** `"input".index("u")` - Returns `4` because `"u"` is the 4th character in `"input"`.
  - **Example:** `"input".index("np")` - Returns `2` because `"np"` starts at the 2nd character in `"input"`.
  - **Example:** `"input".index("daf")` - Returns `0` because `"daf"` is not contained in `"input"`.

```lua
// Example: Finding the index of a character in a string
indexU = "input".index("u")
// indexU contains 4
```

- `.replace(in1,in2)` : Returns the input string with (string)in1 replaced with (string)in2.
  - **Example:** `"apple".replace("p", "b")` - Returns `"abble"`.

```lua
// Example: Replacing a substring in a string
newString = "apple".replace("p", "b")
// newString contains "abble"
```

- `.regex("in1")` : Matches the input string and returns an array of matches to the (string)in1 regular expression.
  - **Example:** `"hello123".regex("/\\d+/")` - Returns `["123"]`.

```lua
// Example: Matching a string against a regular expression
matches = "hello123".regex("/\\d+/")
// matches contains ["123"]
```

- `.left(in1)` : Gets (integer)in1 number of characters from the left of the input string.
  - **Example:** `"apple".left(2)` - Returns `"ap"`.

```lua
// Example: Getting a substring from the left of a string
leftSubstring = "apple".left(2)
// leftSubstring contains "ap"
```

- `.right(in1)` : Gets (integer)in1 number of characters from the right of the input string.
  - **Example:** `"apple".right(3)` - Returns `"ple"`.

```lua
// Example: Getting a substring from the right of a string
rightSubstring = "apple".right(3)
// rightSubstring contains "
```

## Number Methods

- `.abs`: Returns the absolute value of any input.
  - **Example:** `-5.abs` - Returns `5`.

- `.clamp(number-low, number-high)`: Clamps the input value between the specified "number-low" and "number-high" values.
  - **Example:** `10.clamp(0, 5)` - Returns `5` because 10 is clamped between 0 and 5.

- `.sqrt`: Returns the square root of the input.
  - **Example:** `25.sqrt` - Returns `5`.

- `.sign`: Returns the sign of the input.
  - **Example:** `100.sign` - returns "+"
  - **Example:** `-40.sign` - returns "-"

### Trigonometric Methods:

- `.sin`: Calculates the sine of the input.
  - **Example:** `90.sin` - Returns `1` because the sine of 90 degrees is 1.

- `.cos`: Calculates the cosine of the input.
  - **Example:** `0.cos` - Returns `1` because the cosine of 0 degrees is 1.

- `.tan`: Calculates the tangent of the input.
  - **Example:** `45.tan` - Returns `1` because the tangent of 45 degrees is 1.

### Rounding Methods:

- `.round`: Rounds a number to the nearest integer.
  - **Example:** `3.6.round` - Returns `4`.

- `.ceiling`: Rounds a number to the nearest and biggest integer.
  - **Example:** `3.2.ceiling` - Returns `4`.

- `.floor`: Rounds a number to the nearest and smallest integer.
  - **Example:** `3.8.floor` - Returns `3`.

### Arithmetic Operations:

- `.multiply(int)`: Multiplies a number by the specified integer.
  - **Example:** `2.5.multiply(2)` or `2.5.*(2)` - Returns `5`.

- `.divide(int)`: Divides a number by the specified integer.
  - **Example:** `10.divide(2)` or `10./(2)` - Returns `5`.

- `.add(int)`: Adds an integer to the number.
  - **Example:** `3.add(2)` or `3.+(2)` - Returns `5`.

- `.minus(int)`: Subtracts an integer from the number.
  - **Example:** `7.minus(2)` or `7.-(2)` - Returns `5`.

### Other

- `.dist(,)`: Finds the distance between two x y values.
  - **Example:** `[10,5,10,0].dist()` or `[10,5].dist(10,0)` - Returns `5`.

- `.getcol`: Gets the color at an x,y.
  - **Example:** `[100,50].getcol` - Returns the color at x=100 y=50 within the current frame.

- `.new("")`: Creates some data with a specific type.
  - `"Array"` : `"Array".new(5)` - Returns `["","","","",""]`.
  - `"String"` : `"String".new(5)` - Returns `"     "` (a string with 5 characters).

## Convert Functions

- `.to("")` : Converts data to different formats.
  - `"upper"` : Example `"APPLES ARE GREAT"`.
  - `"lower"` : Example `"apples are great"`.
  - `"title"` : Example `"Apples Are Great"`.
  - `"mixed"` : Example `"ApPlEs aRe gReAt"`.
  - `"binary"` : Converts inputs from text to binary.
  - `"base64"` : Converts inputs from text to base64.
  - `"unicode"` : Converts inputs from single characters to unicode ids.
  - `"md5"` : Hashes the input to md5.
  - `"lz_raw"` : Compresses the text with lz compression.
  - **Example:** `"apple".to("upper")` - Returns `"APPLE"`.

- `.from("")` : Converts data from different formats.
  - `"binary"` : Converts inputs from binary to text.
  - `"base64"` : Converts inputs from base64 to text.
  - `"unicode"` : Converts inputs from unicode ids to characters.
  - `"lz_raw"` : Decompresses input lz compressed text to plain text.
  - **Example:** `"APPLE".from("lower")` - Returns `"apple"`.

## Array Functions
  - Found [here](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Arrays).

## Input Functions
  - `.ask` - Asks the user for text input (pauses OS until the user enters a value).
  - **Example:** `userInput = "Enter your name: ".ask` - Pauses the script and assigns the user's input to the variable `userInput`.