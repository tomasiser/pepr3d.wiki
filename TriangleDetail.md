# TriangleDetail

The TriangleDetail class allows the user to divide a triangle of the original mesh into smaller, differently colored pieces. The surface of a TriangleDetail can be represented in two formats.

### Internal format

The **primary format** is a collection of PolygonSets. For each color in the triangle, a new PolygonSet is created. The union of all polygons from all PolygonSets would exactly fill the surface of the original triangle. These PolygonSets are stored in ```mColoredPolys_``` map. All painting methods on TriangleDetail, with the exception of painting individual triangles, utilize this representation. 

The **secondary format** is a collection of colored triangles, which are the result of a triangulation of the PolygonSets. Usually, this representation is only temporary, as it gets overwritten each time a new painting operation changes the PolygonSets. These colored triangles are stored in ```mTrianglesExact``` array.

When the user changes the color of one of these detail triangles (from the secondary format), the PolygonSet representation no longer has the correct color stored. This discrepancy is marked via ```mColorChanged``` boolean flag. When this flag is set, any method that works with PolygonSets must first update the PolygonSets from the colored triangles.

This duality of formats allows us to use PolygonSets -- required for CGAL boolean operaitons, and triangles -- required for rendering and other Pepr3D tools.

### Numerical precision
To be numerically stable, TriangleDetail uses an exact Kernel type, provided by the CGAL library. The exact kernel is used for all internal ```Polygon``` and exact triangle operations. While an exact kernel is being used internally, all public methods and their results are using an ordinary, limited-precision kernel. To distinguish between different precision types used in TriangleDetail, the following convention is used:

Types defined on exact kernel (TriangleDetail::K) use shorthand CGAL type names:
- ```Polygon```, ```Point3```, ```Triangle2```, ```Segment2``` ...

Types defined on inexact kernel (DataTriangle::K) use "Pepr" prefix before their shorthand CGAL type name:
- ```PeprPoint2```, ```PeprVector3```, ```PeprTriangle2``` ...

The "Pepr" prefix signifies the type is the same, as in the rest of the Pepr application and can be therefore passed to other methods and tools.