# Commands
```js
Camera Commands

3d "camera" "position" vector3

3d "camera" "rotation" vector3

3d "camera" "fov" number
```
# Methods


## Create a Vector
```js
"vector".new(dimensions)

// Make a new vector2

"vector".new(2)

// Make a new vector3

"vector".new(3)
```

## Project vector3 to 2d
```
[vector3].vproject("camera")
```

## Rotating Vectors
```
[vector2].vrotate(x,y,degrees)

[vector3].vrotate(x,y,z,yaw,pitch,roll)
```

## Find Magnitude of Vector
```
[vector2].vmagnitude

[vector3].vmagnitude
```

## Find Distance Between Vectors
```
[vector2].dist(vector2)

[vector3].dist(vector3)
```