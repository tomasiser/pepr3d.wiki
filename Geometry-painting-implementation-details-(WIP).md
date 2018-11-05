# Triangle painting using per-triangle distance field
Pros:
- Easy conversion to colored stl
- Simple tools

Cons:
- Requires similar triangle size to keep uniform detail density


## Representation
Mesh consists of triangles
- No shared verticies (Vertices at the same position have an instance for each triangle they belong to)
- Every vertex instance has a DF value (-1, 1)
- "-1" means the vertex is farthest from the border, on the FILLED part
- "1" means the vertex is farthest from the border, on the UNFILLED part 
-- TODO -- what value means as a barycentric coordinate

==> Every triangle can be split by a straight line into a filled and empty part



## Requirements for mesh triangle density
- Mesh must be subdivided into triangles of roughly equal size (smaller triangles allow more detail)
- It is not required to subdivide the whole mesh, subdivisions may be created as required by brush strokes

