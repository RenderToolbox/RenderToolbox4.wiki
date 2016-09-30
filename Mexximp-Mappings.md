RenderToolbox allows you to specify mappings that modify the imported 3D scene, before converting to any renderer-native format.  These mappings must use the `destination` `mexximp`.

These mappings will apply to the struct representation of the scene provided by the [mexximp](https://github.com/RenderToolbox3/mexximp) tool that RenderToolbox uses internally.

You can explore this scene representation yourself.  For example:
```
>> [scene, elements] = mexximpCleanImport(which('Dragon.blend'))

scene = 

             cameras: [1x1 struct]
              lights: []
           materials: [1x4 struct]
              meshes: [1x7 struct]
    embeddedTextures: []
            rootNode: [1x1 struct]


elements = 

1x21 struct array with fields:

    name
    type
    path
```

This will give you a `scene` struct which represents the scene in a hierarchical, intuitive way.  It will also give you a struct array `elements`, which is a flattened view of the same scene struct.

# Mexximp Scene Elements


Each element is presented as a JSON object which you could copy into your mappings file.  The property values given will be the defaults.  You could omit any properties to accept the defaults, or change their values to whatever you want.

You should also change the `name` field from `Foo` or `Bar` to the name of an element in your own 3D scene.
