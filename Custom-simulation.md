## Creating an appropriate mesh
This solver is designed to work with meshes created using GMSH and exported in the available 'Matlab' format. When exporting to this format using the GMSH GUI, make sure the 'Save all elements' checkbox is unchecked. This makes sure that physical groups are properly indicated in the mesh file.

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


## Running the custom simulation
Once the input file is saved and the code has been compiled, you can use the 'eigenfem' executable, initially located in the /build/ directory, passing it the path (absolute or relative) to the input file as an argument. 

Assuming your terminal is inside the directory containing the 'eigemfem' executable and the input file is named 'custom.input', the command to run your custom simulation should look like this:
```
./eigenfem /path/to/input/file/custom.input
```

If the input file specifies an output section, the VTK file(s) will be written in the folder specified in this section, with a file name corresponding to the study name also provided in this section.

**IMPORTANT NOTE**: the folders specified for writing output VTK files must already exist. The code will not create them for you otherwise and the execution will fail.