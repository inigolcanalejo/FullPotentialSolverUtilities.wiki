In order to use the workflow follow these steps:
### 1. Install the software indicated in [here](https://github.com/inigolcanalejo/FullPotentialSolverUtilities/wiki#requirements-to-run-the-scripts).

### 2. Open the file MeshRefinement/validation/scripts/preamble.sh with your preferred editor. 

Here we will add the necessary PYTHONPATHs and LD_LIBRARY_PATHs and we will also set the path where to save the SALOME mesh dat-files, the mdpas, the gid outputs and the plots. 

Let us first set the PYTHONPATH for the salome-kratos-converter. The line:

`source /home/inigo/Documents/paths/salomeConverter.sh`

sources the file salomeConverter.sh, which contains the following lines:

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

### 3. Still in MeshRefinement/validation/scripts/preamble.sh change the line:

`input_dir_path=/path/to/desired/directory`

and indicate in which directory you would like to work, i.e. where you would like to save the SALOME mesh dat-files, the mdpas, the gid outputs and the plots.

### 4. Unfortunately, the generation of plots is not completely automatized yet and a given directory tree and files are required. Therefore, copy the following directory:

`Plots/2D/plots`

into the directory you have specified in step 3 for your input_dir_path.

### 5. Finally, open a terminal in:

`MeshRefinement/validation`

and run the bash file named simulation.sh using the following command:

`bash simulation.sh`

Learn more about how simulation.sh works in [What does simulation.sh do?](https://github.com/inigolcanalejo/FullPotentialSolverUtilities/wiki/What-does-simulation.sh-do%3F)

