RenderToolbox defines a few "Generic" scene elements that can be specified in mappings with `destination` `Generic`.

These mappings will apply to PBRT as well as Mitsuba.

# Things That Can Be Generic
In order for RenderToolbox to define a generic scene element:
* PBRT and Mitsuba must agree on a particular behavior.
* We have to know that they agree.
* We have to know how to specify the behavior for both renderers.

So far, this makes for a short list of generic scene elements.

For example, consider a rough metal material.  Both renderers define surface reflectance functions that model metals, and they parametrize the functions in similar ways.  So it would seem that both renderers should agree on metal-related behaviors.  However, the renderers use different surface microfacet models, so it's unclear how to specify the same "roughness" to both renderers.  We may yet figure this out.

# Generic Scene Elements
Here are all of the Generic scene elements that you can specify in the [[mappings file|Mappings File Format]], with `destination` `Generic`.

Each element is presented as a JSON object which you could copy into your mappings file.  The property values given will be the defaults.  You could omit any properties to accept the defaults, or change their values to whatever you want.

You should also change the `name` field from `Foo` to the name of an element in your own 3D scene.

## Materials
Available Generic materials are `matte`, `anisoward`, and `metal`.

### `matte`
The `matte` material is for diffuse, Lambertian reflectors.
```
{
  "name": "Foo",
  "broadType": "materials",
  "specificType": "matte",
  "destination": "Generic",
  "operation": "update",
  "properties": {
    "name": "diffuseReflectance",
    "valueType": "spectrum",
    "value": "300:0 800:0"
  }
}
```

### `anisoward`
The `anisoward` material is for the anisotropic Ward reflectance model.
```
{
  "name": "Foo",
  "broadType": "materials",
  "specificType": "anisoward",
  "destination": "Generic",
  "operation": "update",
  "properties": [
    {
      "name": "diffuseReflectance",
      "valueType": "spectrum",
      "value": "300:0 800:0"
    },
    {
      "name": "specularReflectance",
      "valueType": "spectrum",
      "value": "300:0.5 800:0.5"
    },
    {
      "name": "alphaU",
      "valueType": "float",
      "value": 0.15
    },
    {
      "name": "alphaV",
      "valueType": "float",
      "value": 0.15
    }
  ]
}
```

### `metal`
The `metal` material is for rough metallic reflectors, based on measured parameters "eta" and "k".
```
{
  "name": "Foo",
  "broadType": "materials",
  "specificType": "metal",
  "destination": "Generic",
  "operation": "update",
  "properties": [
    {
      "name": "eta",
      "valueType": "spectrum",
      "value": "300:0 800:0"
    },
    {
      "name": "k",
      "valueType": "spectrum",
      "value": "300:0 800:0"
    },
    {
      "name": "roughness",
      "valueType": "float",
      "value": 0.05
    }
  ]
}
```

## Lights
Coming soon...

## Textures
Coming soon...
