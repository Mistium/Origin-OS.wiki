# Main Loop Label:

- `mainloop:`:
  - This label serves as the entry point for an application's script after the first run cycle. It's where the program starts running after the initial setup.

# Conditional Statements (if):

- `if condition (commands)`:
  - The `if` statement tests a condition. If true, the code within the block (enclosed in parentheses) is executed.

Example:
```osl
if condition (
   command
   command
)
```

- `if condition (commands) else (commands)`:
  - The `if-else` statement allows for an alternative code block to be executed if the condition is false.

Example:
```osl
if condition (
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
```osl
if condition "command"
```

- `if condition "command" else "command"`:
  - Short form with an alternative command for false condition.

Example:
```osl
if condition "command" else "command"
```

# Looping Constructs (loop):

- `loop number-of-times (commands)`:
  - The `loop` statement repeats a block of code a specified number of times.

Example:
```osl
loop 5 (
   command
   command
)
```

- `while condition (commands)`:
  - The `while` statement repeats a block of code while a condition is true.

Example:
```osl
while boolean (
   command
   command
)
```

# Including External Files:

- `import "file_path"` or `import "file_name" "file_type"`:
  - The `import` command runs another OSL file's data, specifying the file by path or name and type.

Example:
```osl
import "path/to/file.osl"
```

# Running Commands in a JSON Array:

- `run ["command","command2"]`:
  - The `run` command loops through a JSON array, executing the specified commands inside the array.

Example:
```osl
run ["command1", "command2"]
```