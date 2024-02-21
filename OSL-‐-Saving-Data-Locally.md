# Basic Save Commands

## Adding data to your application's local storage

```
save "data.txt" "set" "Hello, World!"
```
## Appending to your save data

### same line append
```
save "data.txt" "append" " Goodbye now!"
```
this command when run on our file `data.txt` would update it's value to:
```
Hello, World! Goodbye now!
```

### new line append
(v4.7.7 and later)
```
save "data.txt" "newline" "Goodbye now!"
```
this command when run on our file `data.txt` would update it's value to:
```
Hello, World!
Goodbye now!
```

## Getting data from your save

(use `save-data` in versions 4.7.6 and earlier)

```
save "data.txt" "get"

my_text = save_data
```

## Checking if a save file exists
(v4.7.7 and later)
```
save "data.txt" "exists"

if save_data == true (
  // save_data is `true` if the file exists
) else (
  // save_data is `false` if the file doesn't exist
)
```