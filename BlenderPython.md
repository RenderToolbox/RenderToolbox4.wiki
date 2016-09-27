The BlenderPython example recipe uses a parent scene generated procedurally via the Blender-Python API and a custom python module for RenderToolbox3 Python module.

[[https://raw.githubusercontent.com/RenderToolbox3/RenderToolbox4/gh-pages/ExampleScenes/BlenderPython/CheckerShadowDimples.png]]

_Above, Mitsuba rendered the scene._

#### Description
The parent scene itself is called "CheckerShadow", and models a checkerboard and a cylinder, which casts a shadow on the checkerboard.

See [[Python-driven-Blender]] for more about modeling with Blender and Python in general.

#### Rendering
The example script `rtbMakeCheckerShadowScene.m` produced the image above.