Part of the Series on [[Origin-Scripting-Language|OSL]]

# You can now use websockets in osl! :O

Websockets are super useful ways to send data.

[What is a websocket?](https://www.wikiwand.com/en/WebSocket)

[All websocket methods](https://osl.mistium.com/#M_Websocket)

## Example App

```js
websocket = "echo.websocket.org:443".newWebsocket()
// setup a new websocket connection

websocket.wsSend("hi")

mainloop:
// check if there are new messages
if websocket.wsHasnew() (
  log websocket.wsGetnext()
  // log every message the program recieves
)

if websocket.wsOpen().not (
  log "websocket Disconnected"
  window "stop"
  // close app
)
```