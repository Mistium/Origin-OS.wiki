Part of the Series on [[Origin-Scripting-Language|OSL]]

# Mainloop Label:

`mainloop:`

This label serves as the entry point for an application's script after the first run cycle. It's where the program starts running after the initial setup.

# Conditional Statements:

[If Statements](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-If-Statements)

[Switch Case](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Switch-Case)

# Looping Constructs:

[Loops, for, each](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Looping)

# While and Until:

[While and Until](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-While)

# Import and Modules

[Modules](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Modules)

[Import](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Import)

# Running Commands in a JSON Array:

- `run ["command","command2"]`:
  - The `run` command loops through a JSON array, executing the specified commands inside the array.

Example:
```python
run ["command1", "command2"]
```