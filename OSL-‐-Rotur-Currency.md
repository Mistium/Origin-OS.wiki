In osl you can handle the Rotur Credits that the user has.

Rotur Credits allow for apps to make paid areas of their apps. By only allowing users with a specific item to access certain parts of the app.

## Request a user to transfer

```js
rotur "transfer" amount "username"
```
![Screenshot 2024-08-24 at 10 55 56](https://github.com/user-attachments/assets/62b4fd2f-3b4d-45fa-8aa0-d8737af70e0a)

## Adverts

In osl you can add one advert component that will send a specified user some credits for views that the advert gets.
```
rotur "advert" advert_size username
// an example
```

All advert sizes are:
```
250x250
480x360
50x300
```

![image](https://github.com/user-attachments/assets/cd12aa06-e7e7-45e5-a943-04c8594575cd)

```
mainloop:
goto 0 0
rotur "advert" "250x250" "mist"
// show the advert and send profits to "mist"

import "win-buttons"
```

## The item system

[items](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Items)