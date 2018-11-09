# Triangle painting using triangle splits
- Every triangle can be split by a straight line into a filled and empty part
- Changing this line within one triangle is only matter of attribute update and not a geometry change
- Each color requires one layer (or less when combining using binary counting)


## Implementation
- 8 Triangle types based on which part is filled
- splitting based on _splitValue_ defined for each side
- _splitValue_ defines ratio between both split segments
![](https://i.imgur.com/gFntgDZ.jpg)



## Requirements
- Mesh consists of independent triangles
- No shared vertices (Vertices at the same position have an instance for each triangle they belong to)
- Mesh must be subdivided to create high-frequency detail


