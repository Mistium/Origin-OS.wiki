# Info

The 3d system only works on apps in fullscreen

# Setting up the 3d environment

## Starting the environment

```js
3dr "setup"
// this puts the window into fullscreen so that the scripts can run
```

## Setting up the camera

```js
3dr "setup_perspective" fov min max

3dr "setup_orthographic" min max

// min and max are the minimum and maximum draw distances for rendering
```

# Managing assets

## Making and deleting a mesh

```js
mesh = newMesh()
// returns a mesh id and makes a new mesh

mesh.meshDelete()
// delete the mesh

log mesh.meshExists()
// logs true/false of if the mesh exists
```

## Rendering a mesh

```js
3dr "draw_mesh" mesh

3dr "draw_mesh_at" mesh x y z
```

## Mesh info

```js
log mesh.meshExists()
// mesh exists? true/false

log mesh.meshHasTexture()
// check if a mesh has a texture
```

# Example code
```js
3dr "setup"
cam_x = 0
cam_y = 0
cam_z = 0
plane_x = [-1,1,-1,-1,1,1]
plane_y = [-1,-1,1,1,-1,1]
plane_u = [0,100,0,0,100,100]
plane_v = [0,0,100,100,0,100]
// setup xy and uv

grid_texture = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAAAXNSR0IArs4c6QAAAARzQklUCAgICHwIZIgAAABfSURBVFhH7daxCQBBCERRtxD7L8HAJjawC1sQ7uDgGtgNJvnmA8NLxpWZjx3czHwpdz9Im/35RQEEEEAAAQTkAhGhXUN5gaq6Eujuu3+AAggggAACCMgF9t7aNVQXeAH0+VkwQQSNOAAAAABJRU5ErkJggg=="
plane = meshNew()
3dr "set_mesh_xy" plane plane_x plane_y
3dr "set_mesh_texture_url" plane grid_texture "repeat"
3dr "set_texture_uv" plane plane_u plane_v
3dr "mipmap" plane "smooth"
3dr "start_perspective" 90 0.01 1000
// setup fov, mindist, maxdist

mainloop:
cursor "hide"
3dr "to_view_space"
// select the view space

3dr "reset_transform"
// start transformation

3dr "rotate" "x" 0 - mouse_y
3dr "rotate" "y" mouse_x
// camera rotation

3dr "transform_view_to_world" ( "a".pressed - "d".pressed ) 0 ( "w".pressed - "s".pressed )
// movement

cam_x += 3drTransformX()
cam_y += 3drTransformY()
cam_z += 3drTransformZ()
3dr "transform_xyz" cam_x cam_y cam_z
// offset the camera position by the change

3dr "clear"
// clear the screen

3dr "to_world_space"
// select the world space

3dr "reset_transform"
// start a new transformation

3dr "scale_xyz" 100 100 100
// scale the mesh

3dr "rotate" "x" 90
// rotate the mesh

3dr "draw_mesh" plane
// render the "plane" mesh

loc 2 2 10 -20
text `${fps} ${cam_x} ${cam_y} ${cam_z}` 10
// render ui info
import "win-buttons"
```