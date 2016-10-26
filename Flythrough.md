The Flythrough example combines two 3D models: a night club and the Millenium Falcon.  It makes the Falcon fly through the night club.

The NightClub scene [Turbosquid.com](http://www.turbosquid.com/FullPreview/Index.cfm/ID/711367).  Thanks to user [Lip1996](http://www.turbosquid.com/Search/Artists/Lip1996) for sharing it.

The MilleniumFalcon scene is from [tf3dm.com](http://tf3dm.com/3d-model/millenium-falcon-82947.html).  Thanks to user [ideastudio](http://tf3dm.com/user/ideastudio) for sharing it.

Work in progress...

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-14-18-28-35/rtbMakeDragon/images/PBRT/rtbMakeDragon-PBRT.png]]

_Above, PBRT rendered the scene._

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-14-18-28-35/rtbMakeDragon/images/Mitsuba/rtbMakeDragon-Mitsuba.png]]

_Above, Mitsuba rendered the scene._

# Description
The parent scene contains the dragon model placed in a cube-shaped box with a floor, ceiling, and 2 walls.  Two area lights illuminate the dragon from the left and right of the camera.

The dragon is manipulated to use a beige-looking reflectance.  The floor, ceiling, and walls are manipulated to use gray-looking reflectances.  The area lights are manipulated to use the CIE D65 "daylight" spectrum.

# Rendering
Use the script `rtbMakeDragon.m` to produce the images above.

# Color Checker Variant
DragonColorChecker is a variant of the Dragon recipe.  It produces a family of 24 renderer-native scene files and renderings, one with each of the [Color Checker](http://en.wikipedia.org/wiki/ColorChecker) colors applied to dragon's diffuse reflectance.

Use the script `rtbMakeDragonColorChecker.m` to produce the variant images below.

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-14-18-28-35/rtbMakeDragonColorChecker/images/PBRT/rtbMakeDragonColorChecker-PBRT.png]]

_Above, PBRT rendered the scene._

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-14-18-28-35/rtbMakeDragonColorChecker/images/Mitsuba/rtbMakeDragonColorChecker-Mitsuba.png]]

_Above, Mitsuba rendered the scene._

# Materials Variant
DragonMaterials is a variant of the Dragon recipe.  It produces a family of four renderer-native scene files and renderings, each with a different material for the dragon.  The materials are beige matte, blue plastic, silver metal, and clear glass.  Note that PBRT and Mitsuba materials are not all equivalent.  For example, "plastic" materials can have different specular highlights, and "glass" materials behave so differently that they must be rendered with different integrators, producing very different outputs.

Use the script `rtbMakeDragonMaterials.m` to produce the variant images below.

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-14-18-28-35/rtbMakeDragonMaterials/images/PBRT/rtbMakeDragonMaterials-PBRT.png]]

_Above, PBRT rendered the scene._

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-14-18-28-35/rtbMakeDragonMaterials/images/Mitsuba/rtbMakeDragonMaterials-Mitsuba.png]]

_Above, Mitsuba rendered the scene._
