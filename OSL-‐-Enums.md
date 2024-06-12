This is how you use an enum

```js
enum "StateEnum" [
  "mainmenu",
  "crafting"
]

state = StateEnum."mainmenu"
log state
mainloop:
  if state == StateEnum."mainmenu" (
    //mainmenu code
  )
  if state == StateEnum."crafting" (
    //crafting code
  )
  import "win-buttons"
```

equivalent with array
```js
states = [
  "mainmenu",
  "crafting"
]

state = states.[1]
mainloop:
  if state == states.[1] (
    // mainmu code
  )
  if state == states.[2] (
    // crafting code
  )
```

equivalent with object
```js
states = {
  "mainmenu":"1",
  "crafting":"2"
}

state = states.mainmenu
mainloop:
  if state == states.mainmenu (
    // mainmu code
  )
  if state == states.crafting (
    // crafting code
  )
```