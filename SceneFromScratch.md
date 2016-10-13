The SceneFromScratch example constructs a 3D scene from scratch, entirely within Matlab.

This takes advantage of the [mexximp](https://github.com/RenderToolbox/mexximp) tool which RenderToolbox uses under the hood to load 3D scenes into Matlab structs.  Instead of loading a scene, this example simply creates a struct of the appropriate format.

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-11-20-50-56/rtbMakeSceneFromScratch/images/Mitsuba/rtbMakeSceneFromScratch-Mitsuba.png]]

_Above, Mitsuba rendered the scene._

# Description
The created scene contains a sphere with a purple-looking matte reflectance.  The sphere floats in front of a large flat panel with a matte reflectance and spatially-varying texture taken from an image of a stone wall.

Three spot lights illuminate the sphere, one aligned with each of the XYZ coordinate axes, and each using a daylight spectrum.  In addition, a spectrally uniform "distant" light source illuminates the sphere and wall, causing the sphere to cast a shadow on the wall.

The camera views the sphere and wall from an oblique angle.

# Rendering
Use the script `rtbMakeSceneFromScratch.m` to produce the image above.

# Internals
Much of the work in this example takes place in the function [rtbMakeTestScene()](https://github.com/RenderToolbox/RenderToolbox4/blob/master/ExampleScenes/SceneFromScratch/rtbMakeTestScene.m) which is part of this example.  This function produces a scene struct of the same format as the scene structs produced by mexximp, when translates Assimp scenes to Matlab structs.

In order to get the format right, `rtbMakeTestScene()` uses a utility called `mexximpConstants()`, which returns constant string values and templates for correctly formatted structs, as used by mexximp.

# Exporting
In addition to rendering the generated scene, this example exports the same scene to a Collada 3D scene file.  This uses the script [rtbExportTestScene](https://github.com/RenderToolbox/RenderToolbox4/blob/master/ExampleScenes/SceneFromScratch/rtbExportTestScene.m) which is part of this example.  In turn, this script uses a mexximp utility called `mexximpExport()` which accepts a scene struct and passes it to Assimp for exporting to file.

The exported scene is called [rtbSceneFromScratch.dae](https://github.com/RenderToolbox/RenderToolbox4/blob/master/ExampleScenes/SceneFromScratch/rtbSceneFromScratch.dae) and is included with this example.  It should be viewable by many programs that support Collada, including [Blender](https://www.blender.org/), [MeshLab](http://meshlab.sourceforge.net/), and OS X [Preview](https://en.wikipedia.org/wiki/Preview_(macOS)).
