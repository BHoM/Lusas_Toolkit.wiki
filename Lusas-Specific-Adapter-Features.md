## Elements
### Naming Conventions
Lusas geometry objects (points, lines and surfaces) are pushed using the following naming convention:
- `"P" + node.CustomData[AdapterID];` **e.g. P1, P2, P3**
- `"L" + bar.CustomData[AdapterID];` **e.g. L1, L2, L3**
- `"S" + panelPlanar.CustomData[AdapterID];` **e.g. S1, S2, S3**

## Properties
### Mesh
The FEMesh is not supported by Lusas which uses it's own meshing algorithim with the user defining the constraints. Therefore, two custom objects have been created for 1D and 2D elements:
- MeshSettings1D
- MeshSettings2D

MeshSettings2D have not been fully integrated in to PanelPlanar objects, and therefore can only be pushed as MeshSettings2D.

MeshSettings1D are fully integrated in to Bar objects, the following points are worth noting:
1. The Mesh1DSettings are stored in the CustomData for Bar objects
2. It is stored under the "Mesh" key
3. Some properties of a Lusas Mesh Object (OrientationAngle, FEAType and BarReleases) are properties of the Bar object. Therefore, multiple mesh objects may be created to accommodate different configurations. See (LINK TO NAMING CONVENTIONS).

### Naming Conventions
Lusas property objects are pushed using the following naming convention:
- `"G" + sectionProperty.CustomData[AdapterID] + "/" sectionProperty.Name;` **e.g. G1/SHS 200x200x10**
- `"G" + property2D.CustomData[AdapterId] + "/" + property2D.Name;` **e.g. G2/20mm**
- `"Me" + meshSettings1D.CustomData[AdapterID] + "/" + meshSettings1D.Name + "\\" + bar.FEAType.ToString() + "|" + bar.barRelease.StartRelease + "," bar.barRelease.EndRelease;` **e.g. Me1/ExampleMesh\\Flexural|MyMz,MyMz**
- `"L" + bar.CustomData[AdapterID] + "/ LocalAxis";` **e.g. L1/LocalAxis**
- `"M" + material.CustomData[AdapterID] + "/" material.Name;` **e.g. M1/S355**
- `"Sp" + constraint.CustomData[AdapterID] + "/" + constraint.Name;` **e.g. Sp1/Pinned**
- `"Me" + meshSettings2D.CustomData[AdapterId] + "/" + meshSettings2D.Name;` **e.g. Me1/4x4_divisions**

WARNING: Therefore, the following are illegal characters when naming properties:
- "/" e.g. material.Name = "C40/50";
- "\\" - this is only applicable to Mesh1DSettings
- "|" - this is only applicable to Mesh1DSettings

Using these characters will result in errors when pulling information from Lusas when pushing and when dependency types are invoked.

## Loads
### Loadcase/LoadCombination Numbering
Loadcase numbers can be forced when loadcases are pushed to Lusas. There are some limitations in doing so (see known issues). By assigning a zero number to loadcases or loadcombinations, the next sequential number will be used in Lusas.

### Bar Loads
The following loads that use a distance parameter are relative (0 ≤ x ≤ 1.0):
- BarDistributedLoad
- BarPointLoad

### Naming Conventions
Lusas load objects are pushed using the following naming convention:
- `"BPl" + bhomBarPointLoad.CustomData[AdapterId] + "/" + bhomBarPointLoad.Name;` **e.g. BPl1/Lighting Column**
- `"Pl" + pointForce.CustomData[AdapterId] + "/" + pointForce.Name;` **e.g. Pl1/Cable_Load**
- `"Dl" + distributedLoad.CustomData[AdapterId] + "/" + distributedLoad.Name;` **e.g. Dl1/WindX+**
- `"Gl" + gravityLoad.CustomData[AdapterId] + "/" + gravityLoad.Name;` **e.g. Gl1/Self_weight**
- `"Lc" + loadcase.CustomData[AdapterId] + "/" + loadcase.Name;` **e.g. Lc1/Wind loading**
- `"Lc" + loadCombination.CustomData[AdapterId] + "/" + loadCombination.Name;` **e.g. LC1/ULS-1_Unfavourable**
- `"Pd" + pointDisplacement.CustomData[AdapterId] + "/" + pointDisplacement.Name;` **e.g. Pd1/Settlement**
- `"Tl" + temperatureLoad.CustomData[AdapterId] + "/" + temperatureLoad.Name;` **e.g. Tl1/Global_Expansion**





