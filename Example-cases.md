## List of examples

Four example cases are available, showcasing all of the code's features, including the three solvers (modal, linear statics and frequency sweep). After following the installation instructions, these example cases can be run using the created executables in the build folder. Here are links describing each of the examples in terms of problem solved:

- [[Calculation of elastic modes of a beam|Example: Modal]]
- [[Linear statics analysis of a cantilever beam subjected to a bending force|Example: Linear Statics]]
- [[Frequency-domain analysis of a rectangular plate under a central surface force (coarse mesh)|Example: Frequency Sweep (coarse mesh)]]
- [[Frequency-domain analysis of a rectangular plate under a central surface force (fine mesh)|Example: Frequency Sweep (fine mesh)]]

## Running examples

After following the installation instructions, from the build directory, the examples can be run using the following commands:
- Calculation of elastic modes of a beam:
```
./example_modal
```
- Linear statics analysis of a cantilever beam subjected to a bending force:
```
./example_statics
```
- Frequency-domain analysis of a rectangular plate under a central surface force (coarse mesh)
```
./example_frequency_coarse
```
- Frequency-domain analysis of a rectangular plate under a central surface force (fine mesh)
```
./example_frequency_fine
```

After running any of these examples successfully, the results, VTK files showing the deformed mesh, will be written in examples/results/, in a subfolder with the same name as the example's executable file.