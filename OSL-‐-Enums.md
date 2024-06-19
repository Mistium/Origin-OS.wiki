This is how you use an enum

```js
enum states [
  "mainmenu",
  "crafting"
]
```

equivalent with array
```js
states = [
  "mainmenu",
  "crafting"
]
```

equivalent with object
```js
states = {
  "mainmenu":"1",
  "crafting":"2"
}
```

The code that comes after it is the same for all setup implementations
```js
state = states.mainmenu
mainloop:
  if state == states.mainmenu (
    //main menu code
  )
  if state == states.crafting (
    //crafting code
  )
  import "win-buttons"
```