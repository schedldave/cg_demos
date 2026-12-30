# CG Demos
Demos for Computer-Graphic Labs and Lectures

URL: https://schedldave.github.io/cg_demos/

## [Texture Filtering](https://schedldave.github.io/cg_demos/00_texturing/)
Shows the effects of texture filtering (i.e., mipmapping and anisotropic filtering)

## [Texture from an Array](https://schedldave.github.io/cg_demos/00_texture_from_array/)
Write a texture as a `Uint8Array` in JavaScript and see it on a quad (memory layout, row order, flipY) and switch the magnification filter: NEAREST, LINEAR or bicubic (in the shader).
Presets via URL: `?preset=quiz1`, `quiz2`, `quiz3`, `smiley`; options `&flip=1`, `&filter=nearest|linear|cubic`.

## [Alpha Blending](https://schedldave.github.io/cg_demos/00_blending/)
Illustrator for different Alpha Blending modes (i.e., GL_ONE_MINUS_SRC_ALPHA, ...)

## [Z-Buffer](https://schedldave.github.io/cg_demos/00_zbuffer/)
A demo which helps to explain the z-buffer technique (i.e., drawing order and the depth buffer)

## [Shading](https://schedldave.github.io/cg_demos/00_shading/)
Shows simple shading techniques (i.e., Phong, Gourad, and flat shading)

## [Projected Shadows](https://schedldave.github.io/cg_demos/00_projected_shadows/)
How the projection matrix of a planar shadow is built from the light position and the floor height: drag the light, the floor and the object, with live numbers (2D 3x3 or 3D 4x4 matrix).
Start values via URL: `?obj=Star&lx=6&ly=8&lz=2&h=1&all`, `&dim=3`, `&r=30` (rotate the object), `&spin` (spin it in 3D). Rotating the object never changes the matrix.
