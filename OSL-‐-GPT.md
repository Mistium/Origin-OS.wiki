# Creating a new chat

```lua
gpt "new_bot" "name"
```

# Resetting a chat

```lua
gpt "reset" "name"
```

# Bot Setup

```lua
gpt "inform_bot" "name" "data"
```

Example:
```lua
gpt "inform_bot" "name" "You are a master programmer"
```

# Deleting a bot and it's chats

```lua
gpt "delete_bot" "name"
```

# Sending a prompt to a bot

```lua
gpt "send" "prompt" "name"
```
Example:
```lua
got "new_bot" "test_bot"
// create bot

gpt "send" "Hello! how are you?" "test_bot"
// Send to bot

say data
// show the output to the user
```

# Generating images

```lua
gpt "generate_img" "prompt"
```

## Choose a specific model
```lua
gpt "generate_img" "prompt" "OpenJourney V4"
gpt "generate_img" "prompt" "Dreamshaper 8"
gpt "generate_img" "prompt" "Anything V5"
gpt "generate_img" "prompt" "Realistic Vision V5"
```

Example:
```lua

my_image = ""
// setup the variables

mainloop:
// makes sure to run this every frame
if my_image == "" (
  gpt "generate_img" "A penguin on the moon"
  // Send to bot

  my_image = data
  // save the image url to a variable
)
image my_image 100
// draw the image

import "win-buttons"
// imports the window buttons
```

# Generate text with no context and no bots

```lua
gpt "generate_text" "hello, how are you?"
// generates the text

say data
// outputs the text to the user
```

# Get chat history

```lua
gpt "history" "bot_name"
// grab the history of chats with a bot as a json array

history = data
// sets the history variable to a json array of your chats with a specific bot
```