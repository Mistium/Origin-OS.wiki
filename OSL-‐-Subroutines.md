
## Defining Custom Commands:

- **def "name" "input1,input2,input3,input4"**:
   - This command opens a define command block, allowing you to create custom commands that can be reused in your main script.
   - `"name"` is the name of the custom command.
   - `"input1,input2,input3,input4"` represents the input parameters that the custom command can accept.

- **endef**:
   - This command closes the current define command block, indicating the end of the custom command definition.

- **calling a definition:**
   - To use a definition, you must use the definition name and then the inputs, seperated by spaces.
   - `test_definition "hello" 10` Runs the test command with the inputs `"hello"` and `10`