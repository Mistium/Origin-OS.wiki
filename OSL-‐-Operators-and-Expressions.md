# Math equations are a big part of OSL commands, allowing for dynamic systems to be built

## How they function

`if true and false (`

When run through the parser it becomes `if false (` 

Because the and statement replaces `true and false` with `false`

This works the same for all operators and expressions

## Syntax

data (operator) data2

## Operators

1. `"+"`
 - (if both data are integers) adds the number on the right and left together
 - (if either data is not an integer) joins the right and left with a space in-between
 - (if data on left is array) appends data on right to the array
2. `"++"`
 - (if both data are arrays) concatenates the two arrays together
   - example: `["hello"] ++ ["wow"]` would become `["hello","wow"]`
 - (else) joins the two sides together with no spaces
3. `"-"`
 - takes the number on the right away from the number on the left
4. `"/"`
 - divides the number on the left by the number on the right
5. `"*"`
 - (if the data on the left is a number) multiplies the number on the left and right together
  - example: `10 * 3` would become `30`
 - (if the data on the left is text) repeats the text by the number on the right
   - example: `"hello" * 3` would become `"hellohellohello"`
6. `"%"`
 - runs modulus on the left number using the right number
7. `"^"`
 - runs an exponential on the left number
 - `2 ^ 2 is 2 squared` `2 ^ 3 is 2 cubed` 

## Comparisons

1. `"=="`
  - True if both sides are the same (non case sensitive)
2. `"!="`
  - True if both sides aren't the same (non case sensitive)
3. `"==="`
  - True if both sides are the same (case sensitive)
4. `">"`
  - True if the number on the left is bigger than the one on the right
5. `"<"`
  - True if the number on the right is bigger than the one on the left
6. `">="`
  - True if the number on the left is bigger than or equal to the one on the right
7. `"<="`
  - True if the number on the right is bigger than or equal to the one on the left


## Boolean Expressions

1. `"and"`
   - True Examples: `true and true`
   - False Examples: `false and true` `true and false` `false and false`
2. `"or"`
   - True Examples: `true and true` `false and true` `true and false`
   - False Examples: `false and false`
3. `"xor"`
   - True Examples: `true xor false` `false xor true`
   - False Examples: `true xor true` `false xor false`
4. `"nor"`
   - True Examples: `false and false`
   - False Examples: `false and true` `true and false` `true and true`
5. `""`