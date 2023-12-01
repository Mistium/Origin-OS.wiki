# About

Global variables are osl variables, accessed like you would with any osl variable, but they are shared across all applications and are read only unless your application has the "global_variables" permission


# Global OSL Variables:

## Constants

- **null**: An empty variable.
  
- **newline**: The newline character ("\n").
  
- **pi**: The mathematical constant Pi (π).
  
## User

- **user_id**: The ID of the logged-in user.

- **username**: The username of the logged-in user.

- **user_icon**: The URL to the image that the user has set as their profile picture.

## Control

- **mouse_down**: Whether the left mouse button is currently pressed.

- **mouse_right**: Whether the right mouse button is currently pressed.

- **pressed**: The most recently pressed (and still pressed) key.

## Time

- **timer**: The number of seconds since the system's origin was booted.

- **timestamp**: The current Unicode timestamp.

- **timezone**: The timezone configuration.

- **hour**: The current hour.

- **minute**: The current minute.

- **second**: The current second.

- **day**: The current day of the week.

- **day_number**: The current day of the month.

- **month**: The current month.

- **month_number**: The current month number.

- **year**: The current year.
  
- **days**: A JSON array containing days of the week and all the months.

## System Data

- **origin**: Information about the operating system.

- **ports**: Information about currently used ports and associated applications.
  
- **owp_id**: The user's network ID.

- **clipboard**: The content of the clipboard.

- **cursor**: The current state of the cursor.

- **system_accent**: The default application accent color.

- **focused_application**: The window ID of the application currently in focus.

## Battery

- **battery_charging**: Whether the computer is currently charging.

- **battery_percent**: The percentage of the computer's battery charge.

- **battery_time_until_full**: The estimated time until the battery is fully charged.

- **battery_time_until_empty**: The estimated time until the battery is empty.

## Performance

- **fps**: The current frames per second.

- **delta_time**: The time elapsed since the last frame.

## Colours

- **picker_colour**: The picked color.

- **global_accent**: The global application accent color.

## System Data

- **on_mobile**: Whether the system is running on a mobile device.

- **system_url**: The system's current URL.

- **internet_connection**: Whether the computer is connected to the internet.

- **screensize_x**: The horizontal dimension of the screen.

- **screensize_y**: The vertical dimension of the screen.

## Disk Data

- **Disk_Write_Speed**: The speed of disk write operations.

- **Disk_Read_Speed**: The speed of disk read operations.

- **Disk_Total_Writes**: The total number of disk writes.

- **Disk_Name**: The name of the disk.

- **Disks**: Information about available disks.

## Dock Data

- **segments**: A json array of the names of the .ODE files that the dock uses to render itself.

- **dock_location**: The location of the dock.

## Now Playing

- **nowplaying_mediaurl**: The url of the current media

- **nowplaying_title**: The title of the media

- **nowplaying_icon**: The url for the image of the current media

- **nowplaying_subtext**: Secondary data for the current media