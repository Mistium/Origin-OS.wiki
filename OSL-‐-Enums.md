This is how you use an enum

```js
enum "states" [
  "mainmenu",
  "crafting"
]

state = states."mainmenu"
log state
mainloop:
  if state == states."mainmenu" (
    //mainmenu code
  )
  if state == states."crafting" (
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
    // mainmmenu code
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
    // mainmmenu code
  )
  if state == states.crafting (
    // crafting code
  )
```