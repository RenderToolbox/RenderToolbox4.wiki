The Dragon recipe contains a detailed mesh model of a dragon, which was produced at [Stanford University](http://graphics.stanford.edu/data/3Dscanrep/) and made available at [MrBlueSummers.com](http://www.mrbluesummers.com/3572/downloads/stanford-dragon-model).

[[https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/ExampleScenes/Dragon/Dragon%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/ExampleScenes/Dragon/Dragon%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The parent scene contains the dragon model placed in a cube-shaped box with a floor, ceiling, and 2 walls.  Two area lights illuminate the dragon from the left and right of the camera.

The dragon is manipulated to use a beige-looking reflectance.  The floor, ceiling, and walls are manipulated to use gray-looking reflectances.  The area lights are manipulated to use the CIE D65 "daylight" spectrum.

#### Rendering
Use the script `rtbMakeDragon.m` to produce the images above.

#### Color Checker Variant
DragonColorChecker is a variant of the Dragon recipe.  It produces a family of 24 renderer-native scene files and renderings, one with each of the [Color Checker](http://en.wikipedia.org/wiki/ColorChecker) colors applied to dragon's diffuse reflectance.  See [[DragonColorChecker Example Scene]].

Use the script `rtbMakeDragonColorChecker.m` produced the variant images below.

[[https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/ExampleScenes/Dragon/DragonColorChecker%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/ExampleScenes/Dragon/DragonColorChecker%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Materials Variant
DragonMaterials is a variant of the Dragon recipe.  It produces a family of four renderer-native scene files and renderings, each with a different material for the dragon.  The materials are beige matte, blue plastic, silver metal, and clear glass.  Note that PBRT and Mitsuba materials are not all equivalent.  For example, "plastic" materials can have different specular highlights, and "glass" materials behave so differently that they must be rendered with different integrators, producing very different outputs.

Use the script `rtbMakeDragonMaterials.m` to produce the variant images below.

[[https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/ExampleScenes/Dragon/DragonMaterials%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonMaterials%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._
