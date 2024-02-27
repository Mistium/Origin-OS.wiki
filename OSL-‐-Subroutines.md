## Custom Commands

- **def "name" "input1,input2,input3,input4"**:
   - Opens a define command block for creating custom commands.
   - `"name"` is the name of the custom command.
   - `"input1,input2,input3,input4"` represent the input parameters that the custom command can accept.

- **endef**:
   - Closes the current define command block, indicating the end of the custom command definition.

- **Calling a Definition:**
   - To use a definition, you must use the definition name followed by the inputs, separated by spaces.
   - `test_definition "hello" 10` runs the test command with the inputs `"hello"` and `10`.

## Event Command

Place this code in the setup part of your code before the mainloop label.

Events are checked after your script finishes running.

```
event "value1" "condition" "value2"

endev
```

### Conditions

- `"pressed"`: Runs the event if a key is pressed.
- `"=="`: Runs the event if `value1` is the same as `value2`.
- `"!="`: Runs the event if `value1` is different from `value2`.

---

## Example Use

```lua
def "test_command" "input1,input2"
    // Your custom command logic here
    print(input1)
    print(input2)
endef
```

```lua
test_command "hello" 10
```

```lua
event "space" "pressed"
  if touched_ground (
    y_velocity = 30
  )
endev
```

These commands and structures allow you to define custom commands and event-based logic in your OSL script, providing flexibility and organization in your code.