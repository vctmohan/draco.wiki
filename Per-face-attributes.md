At this moment, the only way to do that is using the same approach as the TriangleSoupMeshBuilder. Note that it doesn't prevent you from sharing attribute values between points. In Draco, all attributes contain a map between Point indices and Attribute Value indices and multiple points can be mapped to the same attribute values. This will happen automatically when you use TrangleSoupMeshBuilder (input values will get deduplicated used to compute mapping between the point indices and attribute values). 

See for example this simple [case](https://github.com/google/draco/blob/451b56f4c98b3725d052afce4d97436c36eabc42/src/draco/mesh/triangle_soup_mesh_builder_test.cc#L99) where a cube is created with per-face attribute that has a different value for each of the cube's face. This will construct a mesh with 24 points (3 points for each vertex of the cube), but the mesh will still have only 8 position attribute values where 3 points are always mapped to a single attribute value.

_Originally posted by @ondys in https://github.com/google/draco/issues/311#issuecomment-350816107_

# Additional reading

-  [Steps in creating a simple draco file?](https://github.com/google/draco/issues/116)
-  [Using AddAttribute()](https://github.com/google/draco/issues/28)