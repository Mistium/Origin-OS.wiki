Part of the Series on [[Origin-Scripting-Language|OSL]]

## Variable Assignment:

- **variablename = "assign-data"**:
  - **Description:** Sets a variable with the specified name (`variablename`) to the inputted data ("assign-data").
  - **Example:**
    ```lua
    count = 10
    ```
    This sets the variable `count` to the value `10`.

  - **Example (Setting a variable to an array):**
    ```lua
    array = ["hello", "world"]
    ```
    or 
    ```lua
    array = [
      "hello",
      "world"
    ]
    ```
    This sets the variable `array` to the value `["hello", "world"]`.

  - **Example (Setting a variable to an object):**
    ```lua
    array = {"hello":"world"}
    ```
    or 
    ```lua
    array = {
      "hello":"world"
    }
    ```
    This sets the variable `array` to the value `["hello", "world"]`.


## List Item Assignment:

- **list.[itemnumber] = "assign-data"**:
  - **Description:** Sets the selected item of a list (specified by `[itemnumber]`) to the inputted data ("assign-data").
  - **Example:**
    ```lua
    mylist.[2] = "new_value"
    ```
    This sets the third item in the list `mylist` to the value `"new_value"`.

## JSON Object Key Assignment:

- **object.key("key") = "assign-data"**:
  - **Description:** Sets the selected key of a JSON object (specified by `"key"`) to the inputted data ("assign-data").
  - **Example:**
    ```lua
    myobject.key("name") = "John"
    ```
    This sets the value associated with the key `"name"` in the JSON object `myobject` to `"John"`.

- **object."key" = "assign-data"**:
  - **Description:** Sets the selected key of a JSON object (specified by `"key"`) to the inputted data ("assign-data").
  - **Example:**
    ```lua
    myobject."name" = "John"
    ```
    This sets the value associated with the key `"name"` in the JSON object `myobject` to `"John"`.

- **object.["key"] = "assign-data"**:
  - **Description:** Sets the selected key of a JSON object (specified by `"key"`) to the inputted data ("assign-data").
  - **Example:**
    ```lua
    myobject.["name"] = "John"
    ```
    This sets the value associated with the key `"name"` in the JSON object `myobject` to `"John"`.

---

## Arithmetic Modifiers:

- **variable += 10**:
  - **Description:** Appends ten to the end of a string or adds ten to a number data type.
  - **Example:**
    ```lua
    count += 5
    ```
    This increments the value of the variable `count` by 5.

- **variable \*= 5**:
  - **Description:** Sets the variable to itself multiplied by 5. This operation works only on number data types.
  - **Example:**
    ```lua
    total *= 2
    ```
    This doubles the value of the variable `total`.

- **variable /= 5**:
  - **Description:** Sets the variable to itself divided by 5. This operation works only on number data types.
  - **Example:**
    ```lua
    price /= 2
    ```
    This halves the value of the variable `price`.

- **variable -= 5**:
  - **Description:** Sets the variable to itself minus 5. This operation works only on number data types.
  - **Example:**
    ```lua
    balance -= 10
    ```
    This subtracts 10 from the value of the variable `balance`.

- **variable %= 5**:
  - **Description:** Sets the variable to itself mod 5. This operation works only on number data types.
  - **Example:**
    ```lua
    balance %= 10
    ```
    This does a modulus calculation on the value of `balance`.

These commands and modifiers enable you to manipulate variables, lists, and JSON objects, performing assignments and arithmetic operations as needed in your script.