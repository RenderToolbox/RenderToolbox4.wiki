RenderToolbox defines a few "Generic Scene Elements" that can be specified in mappings files and applied to  with both PBRT and Mitsuba.  Generic scene elements make it easier to specify things like the camera, lights, and materials, because they can be specified once, instead of once per renderer.

Generic scene elements must be specified in the [mappings file](Mappings File Format) with the `destination` = `generic`.

#### Things That Can Be Generic
In order for RenderToolbox3 to define a generic scene element:
* PBRT and Mitsuba must agree on a particular behavior.
* We have to know that they agree.
* We have to know how to specify the behavior for both renderers.

So far, this makes for a short list of generic scene elements.

Consider a rough metal material.  Both renderers define surface reflectance functions that model metals, and they parametrize the functions in similar ways.  So it would seem that both renderers should agree on metal-related behaviors.  However, the renderers use different surface microfacet models, so it's unclear how to specify the same "roughness" to both renderers.  We may yet figure this out.

#### Generic Scene Elements
Here is the list of generic scene elements defined in RenderToolbox.

Coming soon...

##### Materials
Coming soon...

##### Lights
Coming soon...

##### Textures
Coming soon...
