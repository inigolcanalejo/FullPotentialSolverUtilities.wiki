`simulation.sh` is the main bash script that is launched in order to run the workflow. It is used both in 2-dimentions (`MeshRefinement/validation/simulation.sh`) and in 3-dimentions (`MeshRefinement3D/simulation.sh`).

In this tutorial we describe what is inside simulation.sh. We recommend to open the file while following this tutorial in order to understand better its content.

### 1. Setting the paths
The script `scripts/preamble.sh` adds the PYTHONPATHs and LD_LIBRARY_PATHs of the salome-kratos-converter and Kratos. It also sets the directory where the meshes and outputs are going to be saved. For a more detailed explanation of `scripts/preamble.sh` check [How to run a 2D mesh refinement study](https://github.com/inigolcanalejo/FullPotentialSolverUtilities/wiki/How-to-run-a-2D-mesh-refinement-study).


