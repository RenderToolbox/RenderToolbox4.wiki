Here are some notes about what's new in RenderToolbox4.

The previous version was [RenderToolbox3](https://github.com/RenderToolbox3/RenderToolbox3).

Work in progress...

# Summary
The basic [workflow](https://github.com/RenderToolbox3/RenderToolbox4/wiki/How-it-Works#overview) for RenderToolbox4 is the same as in RenderToolbox3.

But lot has changed under the hood to make it better:
 - We now use [Assimp](http://www.assimp.org/) to read and write a variety of 3D scene file formats, instead of just reading Collada files.
 - We now use JSON for the [[Mappings File Format]], instead of the old custom text format.
 - Functions now start with `rtb` in order to distinguish RenderToolbox from other toolboxes that might be on your Matlab path.
 - more below...

# Big Changes
Add "rtb" prefix
Use inputParser
Batch Render Strategies
ToolboxToolbox
Docker

# Small Changes
Add unit test coverage
Remove dynamic library path "hints"
Use plain old "help" documentation

# RenderToolbox3 Compatibility and Migration
We want your old code from RenderToolbox3 to keep working with RenderToolbox4.  To support this, we added a "Collada Strategy" to the internals of RenderToolbox4.  This should behave like RenderToolbox3 by reading Collada scenes and mappings in the old custom text format.

The Collada Strategy works on all of the old Collada-based RenderToolbox3 [Example Scenes](https://github.com/RenderToolbox3/RenderToolbox3/tree/master/ExampleScenes).  We hope it works for your code, too.

However, to encourage you to migrate your code to take advantage of RenderToolbox4, the Collada Strategy will display irritating messages like this:
```
Warning: BatchRender is deprecated and will be removed.
Please use rtbBatchRender instead.
```

For help migrating to RenderToolbox4, please see the new [Example Scenes](https://github.com/RenderToolbox3/RenderToolbox4/tree/master/ExampleScenes).  Many of them do the same things as the old example scenes from RenderToolbox3, so the comparison may be helpful.
