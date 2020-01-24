In order to use the workflow follow these steps:
### 1. Install the software indicated in [here](https://github.com/inigolcanalejo/FullPotentialSolverUtilities/wiki#requirements-to-run-the-scripts).

### 2. Include an alias to salome by adding this line into your bashrc:

`alias salome="/path/to/salome/instalation/SALOME-8.4.0-UB16.04-SRC/salome"`

### 3. Open the file MeshRefinement2D/scripts/preamble.sh with your preferred editor. 

Here we will add the necessary PYTHONPATHs and LD_LIBRARY_PATHs and we will also set the path where to save the SALOME mesh dat-files, the mdpas, the gid outputs and the plots. 

Let us first set the PYTHONPATH for the salome-kratos-converter. The line:

`source /path/to/salomeConverter.sh`

sources the file salomeConverter.sh, which contains the following lines:

`if [[ ":$PYTHONPATH:" != *":/path/to/salomeConverter:"* ]]; then`  
`  export PYTHONPATH="$PYTHONPATH:/path/to/salomeConverter"`  
`fi`  
`echo "Path for Salome Converter Set"`

Please create the same file and source it. The same holds for:

`source /path/to/kratos.sh`

which is:

`if [[ ":$PYTHONPATH:" != *":/path/to/Kratos/bin/Release:"* ]]; then`  
    `  export PYTHONPATH="$PYTHONPATH:/path/to/Kratos/bin/Release"`  
    `  export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/path/to/Kratos/bin/Release/libs"`  
    `  export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/path/to/intel/mkl/lib/intel64"`  
`fi`  
`echo "kratosMaster04 set"` 

Note that I am also adding the license of intel mkl in order to use its solvers. This is not a must.

### 4. Still in MeshRefinement2D/scripts/preamble.sh change the line:

`input_dir_path=/path/to/desired/directory`

and indicate in which directory you would like to work, i.e. where you would like to save the SALOME mesh dat-files, the mdpas, the gid outputs and the plots.

By now the preamble.sh file will appear changed in your git repository. In order not to commit the changes in this file you can run:

`git update-index --skip-worktree path/to/preamble.sh`

### 5. Finally, open a terminal in:

`MeshRefinement2D`

and run the bash file named simulation.sh using the following command:

`bash simulation.sh`

Learn more about how simulation.sh works in [What does simulation.sh do](https://github.com/inigolcanalejo/FullPotentialSolverUtilities/wiki/What-does-simulation.sh-do).

