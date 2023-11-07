# What are these?

Default OSL variables are variables specific to an OSL_window/OSL_process

They are like local variables that report on data about the process or about the process's container (the window)


# Default OSL Variables:

1. **wincreatetime**: The time when the window was created.

2. **mouse_x** and **mouse_y**: The position of the mouse cursor in relation to the window.

3. **window_shown**: Whether the background of the window is currently visible.

4. **window_resizable**: Whether the window can be resized by the user.

5. **window_focused**: Whether the current window is in focus (i.e., the application the user is currently interacting with).

6. **window_colour**: The background color of the current window.

7. **window_width** and **window_height**: The dimensions (in pixels) of the current window.

8. **window_name**: The name or title of the current window.

9. **window_id**: The identifier (ID) of the current window.

10. **passed_data**: Data passed to the current application by its parent application.

11. **accent_colour**: The accent color of the current application.

12. **parent**: The window ID of the current application's parent application.

13. **parent_file**: A JSON array of information about the current application's parent application.

14. **parent_file_id**: The file ID of the current application's parent application's file.

15. **my_desktop**: The desktop of the current window.

16. **current_file**: The file ID of the current .app file.

17. **file_dropped**: The file ID of the last file that was drag-and-dropped onto the window.

18. **mouse_x**: The x position of the mouse in relation to the window

19. **mouse_y**: The y position of the mouse in relation to the window