# About

Global variables are osl variables, accessed like you would with any osl variable, but they are shared across all applications and are read only unless your application has the "global_variables" permission


The variables are formatted like this

- `name` : info
  - `example data / value`


# Global OSL Variables:

## Constants

- `null` : An empty variable.
  - ``
  
- `newline` : The newline character
  - `\n`
  
- `pi` : The mathematical constant Pi (π)
  - `3.141592653589793`

- `e` : The mathematical constant e
  - `2.718281828459045`
  
## User

- `user`: A json object of the user data
  - ``` 
    {
      "username":"Guest",
      "accent":"#57cdac",
      "pfp":"https://cdn.discordapp.com/attachments/1147471100742209566/1155532513154965634/R_1_2.png"
    }
    ```

- `username` : The username of the logged-in user.
  - `"Guest"`

- `user_icon` : The URL to the image that the user has set as their profile picture.
  - `"https://cdn.discordapp.com/attachments/1147471100742209566/1155532513154965634/R_1_2.png"`

- `network_username` : The username that your computer uses to interact with other users on the peer to peer network
  - `origin.HkZ4BPFZkaN5WDpNkm`

## Control

- `mouse_down` : Whether the left mouse button is currently pressed.
  - `True`

- `mouse_right` : Whether the right mouse button is currently pressed.
  - `False`

- `pressed` : The most recently pressed (and still pressed) key.
  - `"A"`

## Time

- `timer` : The number of seconds since the system's origin was booted.
  - `32.54`

- `timestamp` : The current Unicode timestamp.
  - `1704238557503`

- `timezone` : The timezone configuration.
  - `GMT+0`

- `hour` : The current hour.
  - `23`

- `minute` : The current minute.
  - `35`

- **second` : The current second.
  - `22`

- `day` : The current day of the week.
  - `"Tuesday"`

- `day_number` : The current day of the month.
  - `2`

- `month` : The current month.
  - `"January"`

- `month_number` : The current month number.
  - `1`

- `year` : The current year.
  - `2024`
  
- `days` : A JSON array containing days of the week and all the months.
  - `["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"]`

- `months` : A Json array containing all the months in a year.
  - `["January","February","March","April","May","June","July","August","October","November","December"]`

## System Data

- `origin` : Information about the operating system.

- `clipboard` : The content of the clipboard.

- `cursor` : The current state of the cursor.

- `global_accent` : The default application accent color.

- `focused_application` : The window ID of the application currently in focus.

## Battery

- `battery_charging` : Whether the computer is currently charging.

- `battery_percent` : The percentage of the computer's battery charge.

- `battery_time_until_full` : The estimated time until the battery is fully charged.

- `battery_time_until_empty` : The estimated time until the battery is empty.

## Performance

- `fps` : The current frames per second.

- `delta_time` : The time elapsed since the last frame.

## Colours

- `picker_colour` : The picked color.

- `global_accent` : The global application accent color.

## System Data

- `on_mobile` : Whether the system is running on a mobile device.

- `system_url` : The system's current URL.

- `network."connected"` : Whether the computer is connected to the internet.

- `network."server_online"` : Whether the account server is online

- `screensize_x`: The horizontal dimension of the screen.

- `screensize_y` : The vertical dimension of the screen.

## Disk Data

- `Disk_Write_Speed` : The speed of disk write operations.

- `Disk_Read_Speed` : The speed of disk read operations.

- `Disk_Total_Writes` : The total number of disk writes.

## Dock Data

- `segments` : A json array of the names of the .ODE files that the dock uses to render itself.

## Now Playing

- `nowplaying` : A Json object that contains info on currently playing media
  - ```
    {
      "playing":a boolean of if the user has paused it or not,
      "title":"the title of the media",
      "url":"url of the current media",
      "icon":"url to the current media's image",
      "subtext":"Play A Video"
    }
    ```