# Cursor Commands

In originOS scripting, the cursor commands allow you to control the appearance and behavior of the cursor within the graphical user interface. The cursor can represent different states or styles, enhancing the user experience. Here are the available cursor commands:

## Basic Cursor Styles

- **`cursor "default"`:**
  - Sets the cursor to the default style, typically an arrow.
  - **Use Case:** Resets the cursor to its standard appearance.

  ```osl
  cursor "default"
  ```

- **`cursor "pointer"`:**
  - Sets the cursor to a pointer style, indicating that an element is clickable or interactive.
  - **Use Case:** Ideal for UI elements like buttons or links.

  ```osl
  cursor "pointer"
  ```

- **`cursor "move"`:**
  - Indicates that the cursor is in move mode, allowing users to drag or move elements.
  - **Use Case:** Useful when dragging elements within the interface.

  ```osl
  cursor "move"
  ```

- **`cursor "grab"`:**
  - Sets the cursor to a grabbing hand, indicating the intention to grab or move an object.
  - **Use Case:** Enhances the visual feedback during drag-and-drop interactions.

  ```osl
  cursor "grab"
  ```

- **`cursor "grabbing"`:**
  - Displays a grabbing hand, indicating an active grab or move action.
  - **Use Case:** Provides real-time feedback during dragging operations.

  ```osl
  cursor "grabbing"
  ```

- **`cursor "text"`:**
  - Sets the cursor to a text input style, typically a vertical I-beam.
  - **Use Case:** Indicates the cursor is ready for text input.

  ```osl
  cursor "text"
  ```

- **`cursor "vertical-text"`:**
  - Sets the cursor to a vertical text input style, useful for vertical text input areas.
  - **Use Case:** Specifies the cursor style for vertical text entry.

  ```osl
  cursor "vertical-text"
  ```

- **`cursor "wait"`:**
  - Displays an hourglass or spinning wheel, indicating that the system is processing.
  - **Use Case:** Provides feedback during loading or processing tasks.

  ```osl
  cursor "wait"
  ```

- **`cursor "progress"`:**
  - Sets the cursor to a spinning wheel or hourglass, indicating that a process is ongoing.
  - **Use Case:** Conveys a sense of progress or loading.

  ```osl
  cursor "progress"
  ```

## Extended Cursor Styles

In addition to the basic cursor styles, you can use the following extended cursor styles:

- **`cursor "help"`:**
  - Displays a question mark, indicating that help or information is available.
  - **Use Case:** Suggests that additional information is accessible.

- **`cursor "context-menu"`:**
  - Sets the cursor to a context menu style, indicating that a context menu is available.
  - **Use Case:** Provides visual feedback for right-click or context menu interactions.

- **`cursor "zoom-in"`:**
  - Indicates that the cursor is in zoom-in mode, suggesting the ability to zoom in.
  - **Use Case:** Used for interfaces where zooming in is a supported action.

- **`cursor "zoom-out"`:**
  - Indicates that the cursor is in zoom-out mode, suggesting the ability to zoom out.
  - **Use Case:** Used for interfaces where zooming out is a supported action.

- **`cursor "crosshair"`:**
  - Sets the cursor to a crosshair, often used for precision targeting or drawing applications.
  - **Use Case:** Provides a visual reference for precise actions.

- **`cursor "cell"`:**
  - Displays a cell or box, indicating a selection or highlighting a specific area.
  - **Use Case:** Used in spreadsheet-like interfaces for cell selection.

- **`cursor "not-allowed"`:**
  - Displays a circle with a line through it, indicating that the action is not allowed.
  - **Use Case:** Provides a visual cue that a particular action is restricted.

- **`cursor "copy"`:**
  - Sets the cursor to a copy style, indicating the ability to copy content.
  - **Use Case:** Used in interfaces where copying content is a supported action.

- **`cursor "alias"`:**
  - Displays an alias symbol, suggesting an alias or alternative representation.
  - **Use Case:** Provides visual feedback for alias-related interactions.

- **`cursor "no-drop"`:**
  - Indicates that dropping is not allowed, often displayed during drag-and-drop operations.
  - **Use Case:** Visualizes that dropping an object in the current location is prohibited.

- **`cursor "all-scroll"`:**
  - Sets the cursor to an all-scroll style, suggesting that the entire content can be scrolled.
  - **Use Case:** Used in interfaces where vertical and horizontal scrolling is supported.

- **`cursor "col-resize"`:**
  - Displays a cursor indicating the ability to resize columns horizontally.
  - **Use Case:** Used in interfaces where column resizing is supported.

- **`cursor "row-resize"`:**
  - Displays a cursor indicating the ability to resize rows vertically.
  - **Use Case:** Used in interfaces where row resizing is supported.

- **`cursor "n-resize"` to `cursor "nwse-resize"`:**
  - Various cursors indicating resizing directions (north, east, south, west, etc.).
  - **Use Case:** Visualizes the direction of resizing for specific UI elements.

## Additional Cursor Commands

In addition to changing the cursor style, you can use the following commands to control the cursor's behavior:

- **`cursor "lock"`:**
  - Locks the cursor, preventing it from moving freely across the screen.
  - **Use Case:** Useful when you want to restrict cursor movement during specific UI interactions or gameplay elements.

  ```osl
  cursor "lock"
  ```

- **`

cursor "unlock"`:**
  - Unlocks the cursor, allowing it to move freely again.
  - **Use Case:** Used to release the cursor from a locked state.

  ```osl
  cursor "unlock"
  ```

- **`cursor "hide"`:**
  - Hides the cursor from view.
  - **Use Case:** Often used during specific UI interactions where the cursor's visibility is not required.

  ```osl
  cursor "hide"
  ```

Now you have a comprehensive set of cursor commands to enhance the visual feedback and user interactions in your originOS applications. Choose the appropriate cursor styles and commands based on the specific context and requirements of your interface or game.