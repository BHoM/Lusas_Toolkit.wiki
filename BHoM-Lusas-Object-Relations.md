The following outlines what BHoM type that corresponds to each of the Lusas types supported

## Elements

|BHoM type | Lusas type | Notes | Implementation |
|:---|:---|:---|:---|
| Bar  | Line | Default is a ThickBeam| <ul><li>[x] Read </li><li>[x] Write </li></ul>  | 
| Node | Point | | <ul><li>[x] Read </li><li>[x] Write </li></ul> |
| MeshFace | _NotSupported_ ||<ul><li>[x] Read </li><li>[x] Write </li></ul>  |
| FeMesh | _NotSupported_ | | <ul><li>[x] Read </li><li>[x] Write </li></ul>  |
| RigidLink | _NotImplemented_ |  | <ul><li>[x] Read </li><li>[x] Write </li></ul>  |
| PanelPlanar | Surface | |<ul><li>[x] Read </li><li>[x] Write </li></ul>  |

## Properties

|BHoM type | Lusas type | Notes | Implementation |
:---|:---|:---|:---|
| Material | Isotropic Material | See material type for more details | <ul><li>[x] Read </li><li>[x] Write </li></ul>  | 
| ISectionProperty | Geomtric Line | |<ul><li>[x] Read </li><li>[x] Write </li></ul>  |
| IProperty2D | Geometric Surface | |<ul><li>[x] Read </li><li>[x] Write </li></ul>  |
| LinkConstraint | _NotImplemented_ | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul>  |

## Material type

When a material is pushed to Lusas, a generic Isotropic Material will be created irrespective of the type provided. When the material object is pulled from Lusas, the type will default to Steel.

## Section Properties
### Steel Sections
|BHoM Type | Lusas Type | Notes | Implementation |
|:---|:---|:---|:---|
| RectangleSection | Rectanglular Sections - Solid | |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| BoxSection | Rectangular Sections - Hollow Equal Thickness | |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| FabricatedBoxSection | Rectangular Sections - Hollow Unequal Thickness | 1. Lusas does not support different flange thicknesses. When pushing the top flange thickness is used as the flange thickness. <br> 2. Lusas does not support a weld size, assumed to be the inner radius. </br> |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| CircleSection| Circular Sections - Solid||<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| TubeSection | Circular Sections - Hollow | |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| ISection| I Sections - Equal Flanges | |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| TSection | TSection | |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| FabricatedISection | I Sections - Unequal Flanges | Lusas does not support a weld size, assumed to be the root radius.|<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| AngleSection| L Sections - Single | |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| ChannelSection | C Sections - Unlipped | 1. Channel section implemented through section by profile <br> 2.Toe radius not supported by Lusas </br> |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| ZSection | Z Sections - Unlipped | 1. Unequal flange thickness is not supported by Lusas, the flange thickness is used as the thickness when pushed. <br> 2. Toe radius is not supported by Lusas. </br>|<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| GeneralisedFabricatedBox | _NotSupported_ | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| FreeformSection | _NotImplemented_ | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| KiteSection | _NotSupported_ | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |

### Concrete Sections
|BHoM Type | Lusas Type | Notes | Implementation |
:---|:---|:---|:---|
| CircularSection | _NotImplemented_ | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| FreeFormSection | _NotImplemented_ | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| RectangleSection | _NotImplemented_ | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| SectionFromProfile | _NotImplemented_ | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| TSection | _NotImplemented_ | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |

## Loading

|BHoM Type | Lusas  Type | Notes | Implementation|
:---|:---|:---|:---|
| Loadcase | Load case | | <ul><li>[x] Read </li><li>[x] Write </li></ul> |
| LoadCombinations | Load Combination |  |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| GravityLoad | Body Force | |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| PointForce | Concentrated Load | |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| PointDisplacement | Prescribed Displacement | This can be applied to lines and surfaces in Lusas, if pulled this will return an error |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| PointAcceleration | _Not Implemented_ ||<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| PointVelocity | _Not Implemented_ ||<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| BarUniformlyDistributedLoad | Global Distributed - Per unit Length | If the LoadAxis is Local, then Local Distributed - Line is used |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| BarVaryingDistributedLoad | Internal Beam Distributed | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector|<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| BarPointLoad | Internal Beam Point | |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| BarPrestressLoad | _NotImplemented_ |  |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| BarTemperatureLoad | Temperature | Only uniform temperature supported |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| AreaUniformalyDistributedLoad | Global Distributed - per unit area | If the LoadAxis is local, then Local Distributed - Area is used |<ul><li>[x] Read </li><li>[x] Write </li></ul> |
| AreaTemperatureLoad | Temperature | Only uniform temperature supported |<ul><li>[x] Read </li><li>[x] Write </li></ul> |

## Results

|BHoM Type | Lusas Type | Default Axis |Notes | Implementation |
:---|:---|:---|:---|:---|
| NodeReaction | _NotImplemented_ | Global | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| NodeDisplacement | _NotImplemented_  | Global | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| BarForce | _NotImplemented_  | Local | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| BarDeformation | _NotImplemented_ | Local | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| BarStress | _NotImplemented_ | Local | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| BarStrain | _NotImplemented_ | Local | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| MeshResults | _NotImplemented_ | - | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| GlobalReactions | _NotImplemented_ | Global | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |
| ModalDynamics | _NotImplemented_ | - | |<ul><li>[ ] Read </li><li>[ ] Write </li></ul> |