# Video Player

## Video Methods

- `url` = any string of a video url

- `url.videoinfo("loaded")` - true or false if a video is loaded

- `url.videoinfo("playing")` - true or false if a video is playing

- `url.videoinfo("duration")` - integer in seconds of the video length

- `url.videoinfo("width")` - integer in pixels of the video width

- `url.videoinfo("height")` - integer in pixels of the video height

- `url.videoinfo("current_time")` - integer in seconds of the current time through the video


## Video Commands

The video player is useful for.. well videos

- `video "clearall"` - Deletes all loaded videos from ram

- `video url "clear"` - Deletes a specific video from ram

- `video url "play"` - Plays a speicifc video (works between applications)

- `video url "pause"` - Pauses a specific video (works between applications)

- `video url width title subtext icon` - Renders a video with the video player ui

<img src=https://github.com/Mistium/Origin-OS/assets/92952823/365d39be-d232-41f0-a46c-10158fd510bc width=50%>

## Now Playing API

Title, Subtext and Icon are the variables used with the nowplaying system to allow other apps to access current media

Title is a string of the name of the song or video
Subtext is a string of some extra info
Icon is a url, pointing to a png

Applications can access now playing using the global variables [here](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Global-Variables#now-playing)

Example of the now playing system being used in a dock module:
<br>
![Screenshot 2023-11-07 at 10 55 14](https://github.com/Mistium/Origin-OS/assets/92952823/f48879a7-2b09-4f02-bac8-909d252341e9)