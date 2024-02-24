# Main Loop Label:

- `mainloop:`:
  - This label serves as the entry point for an application's script after the first run cycle. It's where the program starts running after the initial setup.

# Conditional Statements (if):

- `if condition (commands)`:
  - The `if` statement tests a condition. If true, the code within the block (enclosed in parentheses) is executed.

Example:
```lua
if condition (
   command
   command
)
```

- `if condition (commands) else (commands)`:
  - The `if-else` statement allows for an alternative code block to be executed if the condition is false.

Example:
```lua
if condition (
   command
   command
) else (
   command
   command
)
```

- `if condition (commands) else if condition (commands) else (commands)`
  - The `else-if` statement allows for an alternative code block to be executed if the condition is false and another condition is true.

Example:
```lua
if condition (
   command
   command
) else if condition (
   command
   command
) else if condition (
   command
   command
) else (
  command
  command
)
```

- `if condition "command"`:
  - Short form: Executes a single command if the condition is true.

Example:
```lua
if nice == true "say hi"
```

- `if condition "command" else "command2"`:
  - Short form: Executes a single command if the condition is true or a second command if the condition is false.

Example:
```lua
if nice == true "say hi" else "say goodbye" 
```

# Looping Constructs (loop):

- `loop number-of-times (commands)`:
  - The `loop` statement repeats a block of code a specified number of times.

Example:
```lua
loop 5 (
   command
   command
)
```

- `while condition (commands)`:
  - The `while` statement repeats a block of code while a condition is true.

Example:
```lua
while boolean (
   command
   command
)
```

- `until condition (commands)`:
  - The `until` statement repeats a block of code until a condition is true.

Example:
```lua
until boolean (
   command
   command
)
```

# Including External Files:

- `import "file_path"` or `import "file_name" "file_type"`:
  - The `import` command runs another OSL file's data, specifying the file by path or name and type.

Example:
```python
import "path/to/file.osl"
```

# Running Commands in a JSON Array:

- `run ["command","command2"]`:
  - The `run` command loops through a JSON array, executing the specified commands inside the array.

Example:
```python
run ["command1", "command2"]
```