For general issues identified and planned to be fixed see [the issue page](https://github.com/BHoM/Lusas_Toolkit/issues).

There are some known limitations with the Lusas object model that may result in information being lost when pushing to the software. The known limitations are outlined below.

It is important that **all unique** section properties, materials, constraints and releases have a **unique name**, to be able to push all objects to Lusas. Objects with the same name will be treated as the same object.

## General
### Naming of objects
Not all objects in Lusas can be forced to have an ID, therefore we have used the naming of objects to store the AdapterID and additional information (such as releases). 

Therefore, the following characters are to not be used in object names:
- "/"
- "\\"
- "|"

This is logged in [#138](https://github.com/BHoM/Lusas_Toolkit/issues/138)

To be updated once test scripts are used.

## Deletion
### Constraints
When deleting Constraint4DOF or Constraint6DOF, all constraints in Lusas will be deleted. 

//we could check the assignments, but what if it was assigned to both?