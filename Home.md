This is a small repository that contains a couple of utilities for the full potential solver developed in Kratos MultiPhysics.

The main goal is to create a workflow in order to verify and validate the implementations in Kratos. Right now mesh refinement studies (supported both in 2d and 3d) and domain size studies (only supported in 2d) have been implemented. There is also the possibility to add reference solutions from other software or experimental data to the graphs for comparison. 

Currently the workflow only has been tested in Ubuntu 16.04.

### Requirements to run the scripts:
In order to run the scripts one needs to have the following software installed/downloaded:
* [SALOME](https://www.salome-platform.org/): I have [SALOME version 8.4.0](https://www.salome-platform.org/downloads/previous-versions/salome-v8.4.0) installed in my machine, but any version should do. 
* [salome-kratos-converter](https://github.com/philbucher/salome-kratos-converter): this is a tool developed by [Philipp Bucher](https://github.com/philbucher) to create mdpa-files from SALOME dat-files. It can be directly cloned from the repository. I am using the version corresponding to this commit: 28ba7ec9db8e918dfbe01bcbfff115726df1b125
* [KratosMultiphysics](https://github.com/KratosMultiphysics/Kratos). The 2D examples run from master. The 3D examples are under development and will soon be able to be run from master.
* [GiD](https://www.gidhome.com/download/developer-versions/linux64/) and/or [ParaView](https://www.paraview.org/) in order to visualize the results.

### How does the workflow work?
The workflow is basically composed by three modules:
* First, SALOME generates the meshes and exports them into dat-files.
* Second, the salome-kratos-converter creates the mdpa-files from the SALOME dat-files.
* Finally, Kratos runs the simulations.

### How to run a 2D mesh refinement study:
In order to use the workflow follow these steps:
1. Install the software indicated [above](https://github.com/inigolcanalejo/FullPotentialSolverUtilities/wiki#requirements-to-run-the-scripts).

2. Open the file MeshRefinement/validation/scripts/preamble.sh with your preferred editor. Here we will add the necessary PYTHONPATHs and LD_LIBRARY_PATHs and we will also set the path where to save the SALOME mesh dat-files, the mdpas, the gid outputs and the plots. 

Let us first set the PYTHONPATH for the salome-kratos-converter. The line:

`source /home/inigo/Documents/paths/salomeConverter.sh`

sources the file salomeConverter.sh which contains the following lines:

`if [[ ":$PYTHONPATH:" != *":/home/inigo/software/salomeConverter/salomeConverter:"* ]]; then`  
`  export PYTHONPATH="$PYTHONPATH:/home/inigo/software/salomeConverter/salomeConverter"`  
`fi`  
`echo "Path for Salome Converter Set"`

Please create the same file and source it. The same holds for:

`source /home/inigo/Documents/paths/kratosMaster4.sh`

which is:

`if [[ ":$PYTHONPATH:" != *":/home/inigo/software/kratosMaster04/Kratos/bin/Release:"* ]]; then`  
    `  export PYTHONPATH="$PYTHONPATH:/home/inigo/software/kratosMaster04/Kratos/bin/Release"`  
    `  export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/home/inigo/software/kratosMaster04/Kratos/bin/Release/libs"`  
    `  export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/home/inigo/intel/mkl/lib/intel64"`  
`fi`  
`echo "kratosMaster04 set"` 

Note that I am also adding the license of intel mkl in order to use its solvers. This is not a must.

3. Still in MeshRefinement/validation/scripts/preamble.sh change the line:

`input_dir_path=/path/to/desired/directory`

and indicate in which directory you would like to work, i.e. where you would like to save the SALOME mesh dat-files, the mdpas, the gid outputs and the plots.

4. Unfortunately, the generation of plots is not completely automatized yet and a given directory tree and files are required. Therefore, copy the following directory:

`Plots/2D/plots`

into the directory you have specified in step 3 for your input_dir_path.

5. Finally, open a terminal in:

`MeshRefinement/validation`

and run the bash file named simulation.sh using the following command:

`bash simulation.sh`













