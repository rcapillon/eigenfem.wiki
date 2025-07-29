## Creating an appropriate mesh
This solver is designed to work with meshes created using GMSH and exported in the available 'Matlab' format (the file's extension does not matter). When exporting to this format using the GMSH GUI, make sure the 'Save all elements' checkbox is unchecked. This makes sure that physical groups are properly indicated in the mesh file.

The mesh must be comprised only of first-order (4 nodes) tetrahedral elements. Also, there needs to be a number of physical groups (tagged sub-parts of the mesh) in order to identify the whole domain's geometry as well as to apply Dirichlet conditions and forces. 

Physical groups can be 0D (nodes), 2D (triangles) and 3D (tetrahedra). There needs to be a single 3D physical group that identifies the whole simulation 3D domain. There also needs to be at least one 2D physical group (at the very least, the code requires one Dirichlet condition applied somewhere). 

It is the user's responsibility to know the tags affected to each physical group, as these tag numbers will need to be specified when applying Dirichlet conditions and forces. The only exception is the single 3D physical group for which the tag number is not read when importing the mesh, as it is simply assumed that it contains the whole 3D domain for the simulation.

## Creating a custom input file
The input file can be written with a text editor and can be given any name and extension. Regardless of the extension, the code will read the input file as a text file and look for various sections and subsections defining the mesh, model, solver and output options required for running a simulation.

The input file will be comprised of sections and subsections delimited like this:
```
# SECTION NAME
## SUBSECTION 1
## SUBSECTION 2
# END SECTION NAME
```
Also, the last line of the file should always be
```
# END FILE
```

### Sections and subsections in the input file
The sections and subsections help build the Mesh, Model and Solver objects as well as specifying output options (a study name used to name the VTK files and a path where these files will be written).

If this documentation is not clear enough, the users are incited to look at the example input files (*.input) located in the /examples/ folder.

When the user provides values in a subsection that are either a list or a vector, these should be written in a single line with comma-separated values.

The Mesh object requires only the `# MESH` section with a single `## PATH` subsection providing an absolute or relative (to the 'eigenfem' executable's folder) path to the mesh file. So it should look like this:
```
# MESH
## PATH
/path/to/mesh/meshfile.mesh
# END MESH
```

The Model object requires a `# MATERIAL` section providing material properties to construct a material that will be applied to the whole domain. The required properties are mass density (in kg/m^3), Young's modulus (in Pa) and Poisson's ratio (unitless). The corresponding subsections are `## MASS DENSITY`, `## YOUNG MODULUS` and `## POISSON RATIO`, each followed with a single line containing the numerical value for these properties.

The Model object also requires a `# DIRICHLET` section, with a single `## TAGS` subsection and a list of tag numbers on the following line. These groups of 2D elements will be clamped (zero Dirichlet condition) during the simulation.

Optionnaly, a Rayleigh damping (proportional to mass and stiffness) can be defined in a `# DAMPING` section with `## MASS` and `## STIFFNESS` subsections providing, on the following line, the coefficients applied to the mass and stiffness global matrices respectively.

Also optionnaly, forces can be defined in a `# FORCES` section. Forces are not involved when using the 'MODAL' solver, but are necessary with the 'STATICS' and 'FREQUENCYSWEEP' solvers in order to obtain a non-zero displacement solution.

The three available types of forces, namely nodal, surface and volume forces, can be defined in `## NODAL FORCE`, `## SURFACE FORCE` and `## VOLUME FORCE` subsections respectively. Multiple subsections defining forces of the same type can be provided, even when applied to the same tag, in which case the forces will be summed at their common location.

The `## VOLUME FORCE` subsection only requires that the following line provide the volume force vector as a list (comma-separated X, Y and Z values). This is because only a single 3D physical group can be handled by the code for now.

The `## NODAL FORCE` and `## SURFACE FORCE` subsections require that the following line provide the tag number where the force will be applied uniformly, followed by another line specifying the force vector as a list.

The solver used in the simulation must be defined with a `# SOLVER` section and a number of subsections specific to the chosen solver. The solver type must be specified on the line following `# SOLVER`. The options are:
- `MODAL`: Calculates a number of elastic modes for the domain under the specified Dirichlet conditions. 
- `STATICS`: Performs a linear statics analysis under the specified Dirichlet conditions and forces
- `FREQUENCYSWEEP`: Performs a frequency-domain analysis with specified Dirichlet conditions and forces. The problem is solved for a number of frequency points in a range, and the forces are assumed constant at each frequency value.

The `MODAL` solver requires a single `## N MODES` subsection followed by the number of elastic modes to compute on the following line.

The `STATICS` solver requires no subsection, as the necessary Dirichlet conditions and forces must have already been specified elsewhere in the file.

The `FREQUENCYSWEEP` solver requires more subsections. First, either a `## COMPUTE ROM` or `## LOAD ROM` subsection must be given, followed on the next line by either a number of elastic modes to compute and use as a reduced-order basis, or an absolute or relative path to a text file containing the vectors of the reduced basis, with each column (separated by a space) corresponding to each vector and each row containing the value for the various degrees of freedom in their numbering order, respectively.

After this, the `FREQUENCYSWEEP` solver requires 3 subsections defining the frequency range for the sweep as well as the number of frequency points (the points will be evenly spaced). These subsections are `## MIN FREQUENCY`, `## MAX FREQUENCY` and `## N FREQUENCIES` each followed on the following line by the desired value.

The output options are defined in a `# OUTPUT` section. It requires both a `## STUDY NAME` subsection with the next line providing a name used to name the output VTK files, and a `## PATH` subsection with the following line giving the aboslute or relative (to the folder of the 'eigenfem' executable) path to a folder where the output files will be written. Please note that the folders in this path must already exist as the code will not create them for you and the execution will fail if the path does not exist. If the `MODAL` solver was chosen, an extra subsection named `## PLOTTED MODE NUM` allows specifying (on the next line) the mode shape along those calculated that will be output as a VTK file. Please note that mode numbering starts at 0.

## Running the custom simulation
Once the input file is saved and the code has been compiled, you can use the 'eigenfem' executable, initially located in the /build/ directory, passing it the path (absolute or relative) to the input file as an argument. 

Assuming your terminal is inside the directory containing the 'eigemfem' executable and the input file is named 'custom.input', the command to run your custom simulation should look like this:
```
./eigenfem /path/to/input/file/custom.input
```

If the input file specifies an output section, the VTK file(s) will be written in the folder specified in this section, with a file name corresponding to the study name also provided in this section.

**IMPORTANT NOTE**: the folders specified for writing output VTK files must already exist. The code will not create them for you otherwise and the execution will fail.