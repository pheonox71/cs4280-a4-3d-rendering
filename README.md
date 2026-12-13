# 3D Rendering in Raw WebGL2

Hand-built 3D shapes rendered with plain WebGL2 and GLSL shaders, with no graphics library doing the work. Made for **CS 4280 – Computer Graphics** at Weber State University (Spring 2024).

## What it does

- Builds three 3D shapes from scratch as JavaScript classes that generate their own vertices, faces and colors:
  - `Parallelepiped`: a skewed box with per-face colors
  - `Cone`: a cone assembled from a configurable number of triangles
  - `Sphere`: a sphere generated from latitude and longitude rings
- Compiles vertex and fragment shaders and feeds the geometry to the GPU through buffers.
- Applies rotation and other transforms with a 4x4 matrix uniform (`transformBy`) in the vertex shader.
- Animates the shapes and exposes controls (rotation axis, angle, cone axis) through a [dat.GUI](https://github.com/dataarts/dat.gui) panel.

## Tech

JavaScript (ES modules), WebGL2, GLSL ES 3.00, dat.GUI, webpack 4

## Run it

The build tooling dates from 2020 (webpack 4, node-sass 4), so an older Node.js release (12 to 14) works best.

```bash
npm install
npm start
```

Then open the local address that webpack-dev-server prints. `main.js` calls `displayParallelepiped()` and `displayCone()` at the bottom; uncomment `displaySphere()` to see the sphere.

## Layout

- `src/javascripts/main.js`: shape classes, shaders, and display and animation functions
- `src/javascripts/webgl_helper.js`: small WebGL setup helper from the course starter project

## Credits

Built on the course's webpack starter project (MIT license, see `LICENSE`). The shape classes, shaders, transforms and animation in `main.js` are my own work.
