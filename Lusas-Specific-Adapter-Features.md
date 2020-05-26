## Starting the adapter
With the introduction of Lusas180, there has been a shift in how the LusasAdapter is initialised. 
1. Have a Lusas .mdl file specified in a file path for the Adapter component 
2. Open a session of Lusas170 or Lusas180, close any dialogue boxes
3. Active the boolean toggle 
4. The Adapter can now be used the same as any other BHoM Adapter
![LusasAdapter demonstration](https://github.com/BuroHappoldEngineering/BuroHappold_documentation/blob/master/Videos/Lusas_Toolkit/LusasAdapterDemo.gif)


**Note* Some versions of Lusas180 may raise issues when using the Adapter. A registry file (.reg) may be required and can be acquired by contacting Lusas.

## Elements
### Naming Conventions
Lusas geometry objects (points, lines and surfaces) naming conventions are summarised in the following table:

|Lusas Object | Convention | Implementation |
|:---|:---|:---|
| Point | `"P" + node.CustomData[AdapterID];` | P1, P2, P3 |
| Line | `"L" + bar.CustomData[AdapterID];` | L1, L2, L3 |
| Surface | `"S" + panelPlanar.CustomData[AdapterID];` | S1, S2, S3 |

## Properties
### Mesh
The FEMesh is not supported by Lusas which uses it's own meshing algorithim with the user defining the constraints. Therefore, two custom objects have been created for 1D and 2D elements:
- `MeshSettings1D`
- `MeshSettings2D`

MeshSettings1D are fully integrated in to Bar objects, the following points are worth noting:
1. The Mesh1DSettings are stored in the CustomData for Bar objects
2. It is stored under the "Mesh" key
3. Some properties of a Lusas Mesh Object (OrientationAngle, FEAType and BarReleases) are properties of the Bar object. Therefore, multiple mesh objects may be created to accommodate different configurations. See [naming conventions](https://github.com/BHoM/Lusas_Toolkit/wiki/Lusas-Specific-Adapter-Features#naming-conventions-1).
![Mesh1DSettings](https://github.com/BuroHappoldEngineering/BuroHappold_documentation/blob/master/Videos/Lusas_Toolkit/Mesh1DSettings.gif)


MeshSettings2D are stored under the "Mesh" key for Panel objects. These will be pushed as a dependency once [this pull request is merged.](https://github.com/BHoM/Lusas_Toolkit/pull/251)
![Mesh2DSettings](https://github.com/BuroHappoldEngineering/BuroHappold_documentation/blob/master/Videos/Lusas_Toolkit/MeshSettings2D.gif)

### Naming Conventions
Lusas property objects naming conventions are summarised in the following table:

|Lusas Object | Convention | Implementation |
|:---|:---|:---|
| Geometric Line | `"G" + sectionProperty.CustomData[AdapterID] + "/" sectionProperty.Name;` | G1/SHS 200x200x10 |
| Geometric Surface | `"G" + property2D.CustomData[AdapterId] + "/" + property2D.Name;` | G2/20mm |
| Line Mesh | `"Me" + meshSettings1D.CustomData[AdapterID] + "/" + meshSettings1D.Name + "\\" + bar.FEAType.ToString() + "\|" + bar.barRelease.StartRelease + "," bar.barRelease.EndRelease;` | Me1/ExampleMesh\\Flexural|MyMz,MyMz |
| Local Coordinate | `"L" + bar.CustomData[AdapterID] + "/" LocalAxis";` | L1/LocalAxis |
| Material | `"M" + material.CustomData[AdapterID] + "/" material.Name;` | M1/S355 |
| Support | `"Sp" + constraint.CustomData[AdapterID] + "/" + constraint.Name;` | Sp1/Pinned |
| Surface Mesh | `"Me" + meshSettings2D.CustomData[AdapterId] + "/" + meshSettings2D.Name;` | Me1/4x4_divisions |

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
- `BarDistributedLoad`
- `BarPointLoad`

### Load Naming Conventions
Lusas load objects naming conventions are summarised in the following table:

|Lusas Object | Convention | Implementation |
|:---|:---|:---|
| Internal Beam Point |`"BPl" + bhomBarPointLoad.CustomData[AdapterId] + "/" + bhomBarPointLoad.Name;` | BPl1/Lighting Column |
| Concentrated Load | `"Pl" + pointForce.CustomData[AdapterId] + "/" + pointForce.Name;` | Pl1/Cable_Load |
| Distributed Load | `"Dl" + distributedLoad.CustomData[AdapterId] + "/" + distributedLoad.Name;` | Dl1/WindX+ |
| Body Force | `"Gl" + gravityLoad.CustomData[AdapterId] + "/" + gravityLoad.Name;` | Gl1/Self_weight |
| Loadcase | `"Lc" + loadcase.CustomData[AdapterId] + "/" + loadcase.Name;` | Lc1/Wind loading|
| Load Combination | `"Lc" + loadCombination.CustomData[AdapterId] + "/" + loadCombination.Name;` | LC1/ULS-1_Unfavourable|
| Prescribed Displacement |`"Pd" + pointDisplacement.CustomData[AdapterId] + "/" + pointDisplacement.Name;` | Pd1/Settlement |
| Temperature | `"Tl" + temperatureLoad.CustomData[AdapterId] + "/" + temperatureLoad.Name;` | Tl1/Global_Expansion|





