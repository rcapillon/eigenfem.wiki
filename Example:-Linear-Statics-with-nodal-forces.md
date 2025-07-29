# Linear statics analysis with nodal forces

## Geometry
For this example, the geometry is a square plate spread along the X- and Y-directions.

## Characteristics
- A zero Dirichlet condition is imposed on all faces of the plate except for the upper one (highest Z coordinate)
- Nodal forces are applied to 4 nodes on the upper face (the nodes are divided into 2 groups of 2 nodes, each group having a different nodal force value applied)
- The problem is solved under linear an elastostatics assumption
- The deformed shape of the mesh is output to a VTK file