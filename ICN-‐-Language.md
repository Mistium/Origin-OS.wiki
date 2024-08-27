# About

Icn files (icons) are a fundamental part of originOS and allow for simple vector images that can be used to convey things.

The icn language is simple and intuitive

# Use Icn3 In your own projects


You Can easily render icn code in your own projects using the sprite and scripts in the sb3 below
https://github.com/Mistium/Origin-OS/blob/main/VersionsSource/Systems/ICN3%20Renderer.sb3

# Basics

## Drawing Lines

To draw a line, you can choose between drawing a full line or continuing from the last point of the previously drawn element.

You can draw a full line using the command below
```js
line x y x2 y2
```

This command will draw a single line between two x,y positions

```js
line 10 10 -10 -10
```

![Screenshot 2024-07-04 at 19 45 57](https://github.com/Mistium/Origin-OS/assets/92952823/530e164c-b3a5-40b8-ba19-7647481e1626)

You can also continue the previous line using cont

```js
cont x y
```
---
```js
line 10 10 -10 -10
line -10 -10 10 -10
```
would draw the exact same thing as
```js
line 10 10 -10 -10
cont 10 -10
```
 
## Setting the colour

You can set the colour of all subsequent lines to be drawn using the command `c`

```
c #hexcode
```

You use the command to set the colour of specific parts of the icon

```
c #555
line 10 10 -10 -10
c #fff
cont 10 -10
```

This draws two connected lines with a darker colour and a lighter colour

![Screenshot 2024-07-04 at 19 49 22](https://github.com/Mistium/Origin-OS/assets/92952823/60fa54a5-2e1d-429e-bafe-360a9ad540ee)

## Setting Line Weight

Sets the weight of the lines in subsequent objects to the specified number value.

```js
w int
```

Example:
```js
w 5
```
Sets the weight of the subsequent lines to 5.

## Drawing Shapes:

### Square

Draws an outline of a square at the specified `(x, y)` position with the given `width` and `height`.

```js
square x y width height
```

Example:
```js
square 10 10 20 20
```

This command draws a square with the center of the square at `(10, 10)` and a width and height of `20`.

### Dot

Draws a single dot at the specified `(x, y)` position.

```js
dot x y
```

Example:
```js
dot 15 15
```

This command draws a dot at position `(15, 15)`.

### Cutcircle

Creates a circle at the specified `(x, y)` position, sets the radius of the circle to "size," rotates the circle to the specified "angle" in degrees, and fills the outline of the circle with "filled" degrees of the line.

```js
cutcircle x y size angle filled
```

Parameters:
- `x`: The x-coordinate of the circle's center.
- `y`: The y-coordinate of the circle's center.
- `size`: The radius of the circle.
- `angle`: The rotation angle of the circle (0 to 36).
- `filled`: The degree of the outline to be filled (0 to 360).

Examples:
```js
cutcircle 0 0 10 0 180
```
Creates an outline of a full circle with a radius of 10 at position `(0, 0)`.

![Screenshot 2024-07-04 at 19 51 46](https://github.com/Mistium/Origin-OS/assets/92952823/d79761e5-c71e-4292-ba85-38ca1f5815da)

```js
cutcircle 0 0 10 0 90
```
Creates an outline of a half circle with a radius of 10 at position `(0, 0)`, facing upwards.

![Screenshot 2024-07-04 at 19 52 21](https://github.com/Mistium/Origin-OS/assets/92952823/a6d5dd75-1b85-481f-8bdc-28011447ad62)

```js
cutcircle 0 0 10 9 90
```
Creates an outline of a half circle with a radius of 10 at position `(0, 0)`, facing right.

![Screenshot 2024-07-04 at 19 52 37](https://github.com/Mistium/Origin-OS/assets/92952823/8e950c2e-ed8a-4b1c-9b42-7a20704dd1f1)

```js
cutcircle 0 0 10 18 90
```
Creates an outline of a half circle with a radius of 10 at position `(0, 0)`, facing downwards.

![Screenshot 2024-07-04 at 19 52 50](https://github.com/Mistium/Origin-OS/assets/92952823/9219d3e2-c459-489d-8222-c83be173063b)

```js
cutcircle 0 0 5 4.5 90
```
Creates a half circle facing north east with a radius of 5.

![Screenshot 2024-07-04 at 19 53 58](https://github.com/Mistium/Origin-OS/assets/92952823/95b9f874-9d3e-4acd-a740-97b5fad9bc1c)

### Ellipsis

To render an ellipsis, use the following command syntax:

```js
ellipse x y width height_multiplier direction
```

Parameters:
- `x`: The x-coordinate of the ellipse's center.
- `y`: The y-coordinate of the ellipse's center.
- `width`: The width in pixels of the ellipse
- `height_multiplier`: The number that the width is multiplied by to get the height
- `direction`: The direction that the ellipse is rotated




# Dynamic Icons

Documentation will exist (eventually)