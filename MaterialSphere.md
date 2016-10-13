The MaterialSphere recipe renders a sphere in three different materials.

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-11-20-50-56/rtbMakeMaterialSphere/images/PBRT/rtbMakeMaterialSphere-PBRT.png]]

_Above, PBRT rendered the scene._

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-11-20-50-56/rtbMakeMaterialSphere/images/Mitsuba/rtbMakeMaterialSphere-Mitsuba.png]]

_Above, Mitsuba rendered the scene._

#### Description
The parent scene contains a mesh approximation of a sphere illuminated by a point light.  The recipe produces a family of 3 renderer-native scene files and renderings, each with a different sphere material: red matte, green Ward material, and gold metal.  Note that PBRT and Mitsuba use different microfacet models, so their "metals" are not exactly the same.

#### Rendering
Use the script `rtbMakeMaterialSphere.m` to produce the images above.

#### Bump Map Variant
MaterialSphereBumps is a variant of the MaterialSphere recipe that adds bumps to the sphere.  The bumps are taken from an image of the earth and applied to the sphere as a [bump map](https://en.wikipedia.org/wiki/Bump_mapping).  Note that PBRT and Mitsuba seem to treat bump maps differently, so their bumps are not the same size and shape.

Use the script `rtbMakeMaterialSphereBumps.m` to produce the variant images below.

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-11-20-50-56/rtbMakeMaterialSphereBumps/images/PBRT/rtbMakeMaterialSphereBumps-PBRT.png]]

_Above, PBRT rendered the scene._

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-11-20-50-56/rtbMakeMaterialSphereBumps/images/Mitsuba/rtbMakeMaterialSphereBumps-Mitsuba.png]]

_Above, Mitsuba rendered the scene._

#### Remodeled Variant
MaterialSphereRemodeled is a variant of the MaterialSphere recipe that uses a [remodeler](https://github.com/RenderToolbox/RenderToolbox4/blob/master/ExampleScenes/MaterialSphere/rtbJitterVertices.m) hook function to modify vertices on the fly during batch processing.

Use the script `rtbMakeMaterialSphereRemodeled.m` to produce the variant images below.

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-11-20-50-56/rtbMakeMaterialSphereRemodeled/images/PBRT/rtbMakeMaterialSphereRemodeled-PBRT.png]]

_Above, PBRT rendered the scene._

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-11-20-50-56/rtbMakeMaterialSphereRemodeled/images/Mitsuba/rtbMakeMaterialSphereRemodeled-Mitsuba.png]]

_Above, Mitsuba rendered the scene._
