`source settings/parameters.sh` reads the defined parameters. So in order to change the parameters you need to modify this file.

There are three types of parameters:

1. Mesh refinement parameters:
   * `Initial_Airfoil_MeshSize` indicates the initial size of the smallest element (typically at the leading and trailing edge)
   * `Number_Of_Refinements` is the number of refinements that are going to be performed
   * `Airfoil_Refinement_Factor` is the factor characterizing the refinement

2. Angle of attack parameters:
   * `Initial_AOA` indicates the initial angle of attack
   * `Number_Of_AOAS` is the number of angles of attack that are going to be computed
   * `AOA_Increment` is the value by which the angle of attack is going to be incremented

3. Domain size study parameters:
   * `Initial_Domain_Size` indicates the initial size of the domain
   * `Number_Of_Domains_Size` is the number of domains that are going to be studied
   * `Domain_Size_Factor` is the factor by which the domain size is going to be increased

It is also possible to set the size in the far-field, but this is hard coded for some of the cases.

### **ATTENTION!! Indicate the parameters without spaces between the name, the equal and the value.**

The following examples do not work and will give an error:

* `Initial_AOA = 5.0`
* `Initial_AOA= 5.0`
* `Initial_AOA =5.0`

Only this will work:

* `Initial_AOA=5.0`