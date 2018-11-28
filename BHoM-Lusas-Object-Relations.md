The following outlines what BHoM type that corresponds to each of the Lusas types supported

## Elements

|BHoM type | Lusas type | Notes |
|:---|:---|:---|
| Bar  | Line | Default is a ThickBeam| 
| Node | Point | | |
| MeshFace | _NotSupported_ ||
| FeMesh | _NotSupported_ | | 
| RigidLink | _NotImplemented_ |  | 
| PanelPlanar | Surface | | 

## Properties

|BHoM type | Lusas type | Notes |
:---|:---|:---|
| Material | Isotropic Material | See material type for more details |
| ISectionProperty | Geomtric Line | |
| IProperty2D | Geometric Surface | |
| LinkConstraint | _NotImplemented_ | |

## Material type

When a material is pushed to Lusas, a generic Isotropic Material will be created irrespective of the type provided. When the material object is pulled from Lusas, the type will default to Steel.

## Section Properties
### Steel Sections
|BHoM Type | Lusas Type |Notes |
:---|:---|:---|
| RectangleSection | Rectanglular Sections - Solid | |
| BoxSection | Rectangular Sections - Hollow Equal Thickness | |
| FabricatedBoxSection | Rectangular Sections - Hollow Unequal Thickness | 1. Lusas does not support different flange thicknesses. When pushing the top flange thickness is used as the flange thickness. <br> 2. Lusas does not support a weld size, assumed to be the inner radius. </br>   |
| CircleSection| Circular Sections - Solid| |
| TubeSection | Circular Sections - Hollow | |
| ISection| I Sections - Equal Flanges | |
| TSection | TSection | |
| FabricatedISection | I Sections - Unequal Flanges | Lusas does not support a weld size, assumed to be the root radius. |
| AngleSection| L Sections - Single |  |
| ChannelSection | C Sections - Unlipped | 1. Channel section implemented through section by profile <br> 2.Toe radius not supported by Lusas </br> |
| ZSection | Z Sections - Unlipped | 1. Unequal flange thickness is not supported by Lusas, the flange thickness is used as the thickness when pushed. <br> 2. Toe radius is not supported by Lusas. </br> |
| GeneralisedFabricatedBox | _NotSupported_ | |
| FreeformSection | _NotImplemented_ | |
| KiteSection | _NotSupported_ | |

### Concrete Sections
|BHoM Type | Lusas Type |Notes |
:---|:---|:---|
| CircularSection | _NotImplemented_ | |
| FreeFormSection | _NotImplemented_ | |
| RectangleSection | _NotImplemented_ | |
| SectionFromProfile | _NotImplemented_ | |
| TSection | _NotImplemented_ | |

## Loading

|BHoM Type | Lusas  Type | Notes |
:---|:---|:---|
| Loadcase | Load case | |
| LoadCombinations | Load Combination |  |
| GravityLoad | Body Force | |
| PointForce | Concentrated Load | |
| PointDisplacement | Prescribed Displacement | This can be applied to lines and surfaces in Lusas, if pulled this will return an error |
| PointAcceleration | _Not Implemented_ ||
| PointVelocity | _Not Implemented_ ||
| BarUniformlyDistributedLoad | Global Distributed - Per unit Length | If the LoadAxis is Local, then Local Distributed - Line is used |
| BarVaryingDistributedLoad | Internal Beam Distributed | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector|
| BarPointLoad | Internal Beam Point | |
| BarPrestressLoad | _NotImplemented_ |  |
| BarTemperatureLoad | Temperature | Only uniform temperature supported |
| AreaUniformalyDistributedLoad | Global Distributed - per unit area | If the LoadAxis is local, then Local Distributed - Area is used |
| AreaTemperatureLoad | Temperature | Only uniform temperature supported |

## Results

|BHoM Type | Lusas Type | Default Axis |Notes |
:---|:---|:---|:---|
| NodeReaction | _NotImplemented_ | Global | |
| NodeDisplacement | _NotImplemented_  | Global | |
| BarForce | _NotImplemented_  | Local | |
| BarDeformation | _NotImplemented_ | Local | |
| BarStress | _NotImplemented_ | Local | |
| BarStrain | _NotImplemented_ | Local | |
| MeshResults | _NotImplemented_ | - | |
| GlobalReactions | _NotImplemented_ | Global | |
| ModalDynamics | _NotImplemented_ | - | |