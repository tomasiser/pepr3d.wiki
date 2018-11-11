This page describes how would painting work if it used a distance field representation.

1) User makes a single stroke / use of a brush on a model.
- Brush shape is a cylinder
- Find all triangles visible to the user, that are inside the brush
- Compute a BB of the visible triangles and a BB of the brush shape.
- The newly created shape lies inside the intersection of both BBs

- For each point in the BB compute a signed DF to the triangles assuming a set thickness
- Merge the new DF to out df representation 

= = = This needs to to take <16ms for 60fps. Good luck :/