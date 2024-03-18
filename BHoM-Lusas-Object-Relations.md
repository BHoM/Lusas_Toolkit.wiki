The following outlines what BHoM type that corresponds to each of the Lusas types supported

## Elements

|BHoM type | Lusas type | Notes | Implementation |
|:---|:---|:---|:---|
| Bar  | Line | Default is a ThickBeam| <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Node | Point | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| MeshFace | _NotSupported_ ||<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FeMesh | _NotSupported_ | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RigidLink | _NotImplemented_ |  | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PanelPlanar | Surface | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Properties

|BHoM type | Lusas type | Notes | Implementation |
:---|:---|:---|:---|
| Material | Isotropic or Orthotropic | See [Materials](https://github.com/BHoM/Lusas_Toolkit/wiki/BHoM-Lusas-Object-Relations#material) for more details | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |  
| ISectionProperty | Geomtric Line | See [Section Properties](https://github.com/BHoM/Lusas_Toolkit/wiki/BHoM-Lusas-Object-Relations#section-properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| SurfaceProperty | Geometric Surface | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LinkConstraint | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Material
When a material is pushed to Lusas, a generic Isotropic or Orthotropic material will be created irrespective of the type provided. When the material object is pulled from Lusas, the type will default to GenericIsotropic or GenericOrthotropic.
|BHoM Type | Lusas Type | Notes | Implementation |
|:---|:---|:---|:---|
| Steel | Isotropic | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Concrete | Isotropic | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Timber | Orhotropic | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Aluminium | Isotorpic ||<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GenericIsoptropic | Isotropic | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GenericOrthotropic | Orthotropic | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Section Properties
### Profiles
|BHoM Type | Lusas Type | Notes | Implementation |
|:---|:---|:---|:---|
| RectangleProfile | Rectanglular Sections - Solid | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BoxProfile | Rectangular Sections - Hollow Equal Thickness | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FabricatedBoxProfile | Rectangular Sections - Hollow Unequal Thickness | 1. Lusas does not support different flange thicknesses. When pushing the top flange thickness is used as the flange thickness. <br> 2. Lusas does not support a weld size, assumed to be the inner radius. </br> |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CircleProfile| Circular Sections - Solid||<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TubeProfile | Circular Sections - Hollow | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| IProfile| I Sections - Equal Flanges | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TProfile | TSection | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeneralisedTProfile | _NotSupported_ | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| FabricatedIProfile | I Sections - Unequal Flanges | Lusas does not support a weld size, assumed to be the root radius.|<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AngleProfile| L Sections - Single | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ChannelProfile | C Sections - Unlipped | 1. Channel section implemented through section by profile <br> 2.Toe radius not supported by Lusas </br> |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ZProfile | Z Sections - Unlipped | 1. Unequal flange thickness is not supported by Lusas, the flange thickness is used as the thickness when pushed. <br> 2. Toe radius is not supported by Lusas. </br> | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeneralisedFabricatedBoxProfile | _NotSupported_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FreeformProfile | _NotImplemented_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| KiteProfile | _NotSupported_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

### Sections
|BHoM Type | Lusas Type | Notes | Implementation |
:---|:---|:---|:---|
| SteelSection| GeometricLine | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ConcreteSection| GeometricLine | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TimberSection| GeometricLine | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AluminiumSection| GeometricLine | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GenericSection| GeometricLine | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Loading

|BHoM Type | Lusas  Type | Notes | Implementation|
:---|:---|:---|:---|
| Loadcase | Load case | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadCombinations | Load Combination | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GravityLoad | Body Force ||<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointForce | Concentrated Load ||<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointDisplacement | Prescribed Displacement | This can be applied to lines and surfaces in Lusas, if pulled this will return an error |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointAcceleration | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointVelocity | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarUniformlyDistributedLoad | Global Distributed - Per unit Length | If the LoadAxis is Local, then Local Distributed - Line is used | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarVaryingDistributedLoad | Internal Beam Distributed | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPointLoad | Internal Beam Point | |  <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPrestressLoad | _NotImplemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarTemperatureLoad | Temperature | Only uniform temperature supported |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaUniformlyDistributedLoad | Global Distributed - per unit area | If the LoadAxis is local, then Local Distributed - Area is used |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaTemperatureLoad | Temperature | Only uniform temperature supported |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ContourLoad | _NotImplemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeometricalLineLoad | _NotImplemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Results

|BHoM Type | Lusas Type | Default Axis |Notes | Implementation |
:---|:---|:---|:---|:---|
| NodeReaction | Reaction - Nodal | Global | | <ul><li>[x] Read </li></ul>  | 
| NodeDisplacement | Displacement - Nodal | Global | | <ul><li>[x] Read </li></ul>  | 
| NodeVelocity | _NotImplemented_ | - | | <ul><li>[ ] Read </li></ul>  |
| NodeAcceleratiopn | _NotImplemented_ | - | | <ul><li>[ ] Read </li></ul>  | 
| BarForce | Force/Moment - Thick 3D Beam | Local | | <ul><li>[x] Read </li></ul>  | 
| BarDeformation | Displacement - Feature Extreme | Global| | <ul><li>[x] Read </li></ul>  | 
| BarStress | Stress - Thick 3D Beam | Local | | <ul><li>[x] Read </li></ul>  | 
| BarStrain | Strain- Thick 3D Beam | Local | | <ul><li>[x] Read </li></ul>  | 
| MeshDisplacement | Displacement - Feature Extreme | Global | | <ul><li>[x] Read </li></ul>  | 
| MeshForce | Force/Moment - Thick Shell | Local | | <ul><li>[x] Read </li></ul>  | 
| MeshStress | Stress - Thick Shell | Local | | <ul><li>[x] Read </li></ul>  | 
| MeshVonMises | Various | Local | | <ul><li>[x] Read </li></ul>  | 
| GlobalReactions | _NotImplemented_ | Global | | <ul><li>[ ] Read </li></ul>  | 
| ModalDynamics | _NotImplemented_ | - | | <ul><li>[ ] Read </li></ul>  | 