# Info

Iframes allow you to quickly show websites within Origin and on top of OSL applications.


# New Commands

Below is an example program to show youtube.com
```js
youtube = "https://youtube.com/".iframeNew()
youtube.iframeShow()
// adds the iframe to the window and shows it

// you can also use .iframeHide() to hide the iframe so that the user cant see or interact with it but you 
// don't have to reload the webpage or lose any changes when they want to see the page again

mainloop:
youtube.iframeResize(window_width,window_height - 40)
// resizes the iframe to the window

youtube.iframeGoto(0,-20)
// calls to update the iframe at the xy of the draw cursor

if "up arrow".onpress (
  youtube.iframeRedirect("https://studio.youtube.com")
  // redirects the iframe when the up arrow is pressed
)
if "space".onpress (
  youtube.iframeClose()
  // removes the iframe from the window
)

import "win-buttons"
```
# Commands

## `iframe "getall"`

This command returns an array of all the open iframes in your application.

**Example:**
```bash
iframe "getall"
```

## `iframe "url" "identifier" x y width height`

Opens an iframe and sets the variables `iframe_url` and `iframe_title` to the URL and title of the page they are viewing.

- `"identifier"`: A unique identifier for the iframe.
- `x`: X-coordinate of the iframe's position.
- `y`: Y-coordinate of the iframe's position.
- `width`: Width of the iframe.
- `height`: Height of the iframe.

**Example:**
```bash
iframe "url" "exampleIframe" 100 100 400 300
```

## `iframe "identifier" "show"`

This command shows the iframe identified by the specified identifier.

- `"identifier"`: The unique identifier of the iframe to be shown.

**Example:**
```bash
iframe "exampleIframe" "show"
```

## `iframe "identifier" "hide"`

This command hides the iframe identified by the specified identifier.

- `"identifier"`: The unique identifier of the iframe to be hidden.

**Example:**
```bash
iframe "exampleIframe" "hide"
```

## `iframe "identifier" "redirect" "url"`

This command redirects a specific iframe to a different URL.

- `"identifier"`: The unique identifier of the iframe to be redirected.
- `"url"`: The new URL to which the iframe should be redirected.

**Example:**
```bash
iframe "exampleIframe" "redirect" "https://new-url.com"
```

## `iframe "identifier" "remove"`

This command deletes an iframe identified by the specified identifier.

- `"identifier"`: The unique identifier of the iframe to be removed.

**Example:**
```bash
iframe "exampleIframe" "remove"
```