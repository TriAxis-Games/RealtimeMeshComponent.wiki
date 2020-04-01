### Meshes in the RMC are made up of 2 parts, the vertex buffer, and the index/triangle buffer.

***

**The vertex buffer contains a list of points for your mesh each of which has a position, a normal, a tangent, a vertex color, and 1 or more texture coordinates (UVs).**

1. The position is a 3d point, FVector, in object-space determining the position of the vertex.

2. The normal and tangent are unit vectors used to control lighting.

![Normal, and Tangent Example](https://github.com/Koderz/RuntimeMeshComponent/wiki/Images/NormalTangentBitangent.png)

1. The vertex color is a RGBA value that can be used for a number of things, from coloring, to texture blending.

2. The texture coordinates are used to align textures to the surface. The RMC supports up to 8 texture coordinate channels, and can switch between full precision (32 bit floating point)  and half precision (16 bit floating point) for each component.

***

**The index/triangle buffer is responsible for linking these vertices together into triangles.**

Currently the RMC only supports triangle-lists which mean that for each triangle you want to draw, you will append 3 indices to this array. For Example:

![Indexed Rendering Example](https://github.com/Koderz/RuntimeMeshComponent/wiki/Images/IndexRendering.png)