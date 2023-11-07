
## Array Methods:

1. **.append("string")**:
   - Adds a new element (in this case, a string) to the end of an array.
   - Example: `["hi"].append("goodbye")` results in `["hi", "goodbye"]`.

2. **.index("string")**:
   - Finds the index of a specific element (string) in an array.
   - Example: `["hi", "goodbye"].index("hi")` returns `1`, with array indices starting from 1.

3. **.delete(int)**:
   - Removes an element at a specific index from an array.
   - Example: `["hi", "goodbye"].delete(1)` returns `["goodbye"]`.

4. **.item(int)** or **.[int]**:
   - Retrieves the item at a specific index in the array.
   - Example: `["hi", "goodbye"].item(1)` or `["hi", "goodbye"].[1]` returns `"hi"`.

5. **.join("string")**:
   - Combines all elements of an array into a single string, separated by the specified separator.
   - Example: `["hello", "how are you"].join(", ")` returns `"hello, how are you"`.

6. **.split("string")**:
   - Splits a string into an array of substrings, separated by the specified separator.
   - Example: `"hello, how are you".split(" ")` returns `["hello,", "how", "are", "you"]`.