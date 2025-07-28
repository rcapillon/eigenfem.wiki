# Frequency-domain analysis (fine mesh)

## Geometry
For this example, the geometry is a square plate spread along the X- and Y-directions.

## Characteristics
- A zero Dirichlet condition is imposed on all faces of the plate except for the upper one (highest Z coordinate)
- A surface force is imposed along the Z-axis on a small square at the center of the plate's upper face
- A pre-computed reduced-order basis made up of the first 10 elastic modes is loaded to compute a reduced-order model
- The problem is solved in the frequency domain under linear elastodynamics assumptions, for 300 frequencies linearly spaced between 1200 and 2200 Hz
- The deformed shapes of the mesh for each frequency is output to a VTK file (can be opened as a group with Paraview to obtain an animation)