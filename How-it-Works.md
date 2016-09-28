Here are some more details about how RenderToolbox works.

## Example: ColorChecker Dragon
Let's start with an example.  We'll take a 3D dragon scene, apply some conditions and mappings to change the color of the dragon, do some rendering, then make a nice montage.

#### 3D Model
We'll start with a dragon model which was produced at [Stanford University](http://graphics.stanford.edu/data/3Dscanrep/) and made available at [MrBlueSummers.com](http://www.mrbluesummers.com/3572/downloads/stanford-dragon-model).

We imported this model into [Blender](https://www.blender.org/) to add a box for the dragon to sit in, some meshes to act as area lights, and a camera.  Here's a screen shot from Blender:

<img src="https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/Misc/dragon-model.png" width="50%">

RenderToolbox can read the `.blend` that Blender uses to save scenes.  Under the hood, RenderToolbox uses a library called [Assimp](http://www.assimp.org/) to load the scene into memory, then uses a wrapper called [mexximp](https://github.com/RenderToolbox3/mexximp) to convert the scene into a Matlab struct.

#### Batch Processing with Conditions and Mappings
<img src="https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/Misc/color-checker.jpg" width="50%">

#### Rendering with PBRT and Mitsuba
mPbrt

mMitsuba

#### Image Processing for Viewing
[[https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/Misc/rtbMakeDragonColorChecker-Mitsuba.png]]


## In General
[[https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/Misc/render-toolbox-4.png]]


## More Examples
[[Dragon]]

[[Home]]