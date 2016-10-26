The Flythrough example combines two 3D models: a night club and the Millenium Falcon.  It makes the Falcon fly through the night club.

The NightClub scene [Turbosquid.com](http://www.turbosquid.com/FullPreview/Index.cfm/ID/711367).  Thanks to user [Lip1996](http://www.turbosquid.com/Search/Artists/Lip1996) for sharing it.

The MilleniumFalcon scene is from [tf3dm.com](http://tf3dm.com/3d-model/millenium-falcon-82947.html).  Thanks to user [ideastudio](http://tf3dm.com/user/ideastudio) for sharing it.

Work in progress...

[[https://s3-us-west-2.amazonaws.com/render-toolbox-reference/all-example-scenes/2016-10-14-18-28-35/rtbMakeDragon/images/Mitsuba/rtbMakeDragon-Mitsuba.png]]

_Above, Mitsuba rendered the scene._

# Description
The night club model contains a detailed night club interior, including floor, ceiling, walls, a bar, stools and chairs, and a loft seating area.  For illumination, several meshes are "blessed" as area lights, including a "neon" light running around the walls, and the ceiling itself.  The volume of the night club is filled with a "fog" medium, based on Powdered Sugar.

The millenium falcon model contains a finely detailed version of the [Millennium Falcon](http://starwars.wikia.com/wiki/Millennium_Falcon) star ship from Star Wars.  For illumination the rear  portion of the model is blessed as an area light.

The falcon model is scaled and inserted into the night club in various positions and orientations.  Over several conditions, the falcon appears to fly from the loft seating area, through the club, to a circular rug or landing pad.  The camera also moves, in order to track the falcon.

# Rendering
Use the script `rtbMakeFlythrough.m` to produce the images above.

# Internals
The Flythrough example uses some new RenderToolbox4 features.  It demonstrates a new kind of workflow that favors scripting and exploration in Matlab.  In this workflow, the user is not required to write a conditions file by hand, or a mappings file at all.

Below are some highlights for this new workflow, along with screenshots and links to the code.

## `mexximpCombineScenes()`
The function [mexximpCombineScenes()](https://github.com/RenderToolbox/mexximp/blob/master/utilities/mexximpCombineScenes.m) is used to combine the night club model with the falcon model.

It takes an "outer" scene, the night club, and appends the meshes, materials, and nodes from an "inner" scene, the falcon.  Initially it transforms the falcon geometry to place it at the origin and give it unit size.  This makes the import process predictable.  Then it applies an additional transform to scale and position the falcon geometry relative to the night club geometry.

Here's where the function is [used](https://github.com/RenderToolbox/RenderToolbox4/blob/master/ExampleScenes/Flythrough/rtbMakeFlythrough.m#L25 in this example).

## `mexximpScenePreview()`

## mexximp remodeler

## Mitsuba remodeler

## Generate conditions file by `spline()`