## List of examples

Four example cases are available, showcasing all of the code's features, including the three solvers (modal, linear statics and frequency sweep). After following the installation instructions, these example cases can be run using the created executables in the build folder. Here are links describing each of the examples in terms of problem solved:

- [[Modal analysis|Example: Modal]]
- [[Linear statics analysis with surface force|Example: Linear Statics with surface force]]
- [[Linear statics analysis with nodal forces|Example: Linear Statics with nodal forces]]
- [[Frequency-domain analysis (coarse mesh)|Example: Frequency Sweep (coarse mesh)]]
- [[Frequency-domain analysis (fine mesh)|Example: Frequency Sweep (fine mesh)]]

## Running examples

After following the installation instructions, from the build directory, the examples can be run using the following commands:
- Modal analysis:
```
./example_modal
```
- Linear statics analysis with surface force:
```
./example_statics
```
- Linear statics analysis with nodal forces:
```
./example_statics_nodal
```
- Frequency-domain analysis (coarse mesh)
```
./example_frequency_coarse
```
- Frequency-domain analysis (fine mesh)
```
./example_frequency_fine
```

After running any of these examples successfully, the results, VTK files showing the deformed mesh, will be written in examples/results/, in a subfolder with the same name as the example's executable file.