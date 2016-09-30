RenderToolbox allows you to specify mappings that directly modify PBRT scene files as they are generated.  These mappings must use the `destination` `PBRT`.

These mappings will apply to the object-oriented representation of the PBRT scene provided by the [mPbrt](https://github.com/RenderToolbox3/mPbrt) tool that RenderToolbox uses internally.

# PBRT Scene Elements
Here are several examples of PBRT scene elements that you can specify in the [[mappings file|Mappings File Format]], with `destination` `PBRT`.

Each element is presented as a JSON object which you could copy into your mappings file.  You can change the names, types, and values used in these examples to other names, types, and values that you find in the [PBRT documentation](http://www.pbrt.org/fileformat.html).

## `Camera`
This example modifies properties of the scene perspective camera.

```
{
  "name": "Camera",
  "broadType": "Camera",
  "specificType": "perspective",
  "operation": "update",
  "destination": "PBRT",
  "properties": [
    {
      "name": "lensradius",
      "valueType": "float",
      "value": "0.1"
    },
    {
      "name": "focaldistance",
      "valueType": "float",
      "value": "5"
    }
  ]
}
```

It would produce PBRT syntax like this:
```
# 1_Camera
Camera "perspective" 
  "float lensradius" [0.1] 
  "float focaldistance" [5] 
  ...
```

## `integrator`
This example modifies the default scene integrator to do path tracing.

```
{
  "name": "integrator",
  "broadType": "SurfaceIntegrator",
  "specificType": "path",
  "destination": "PBRT", 
  "operation": "update",
  "properties": {
    "name": "maxdepth",
    "valueType": "integer",
    "value": "8"
  }
}
```

It would produce PBRT syntax like this:
```
# integrator
SurfaceIntegrator "path" 
  "integer maxdepth" [8] 
```

## `sampler`
This example modifies the default scene sampler to use a large number of samples.

```
{
  "name": "sampler",
  "broadType": "Sampler",
  "specificType": "lowdiscrepancy",
  "operation": "update",
  "destination": "PBRT",
  "properties": {
    "name": "pixelsamples",
    "valueType": "integer",
    "value": 2048
  }
}
```

It would produce PBRT syntax like this:

```
# sampler
Sampler "lowdiscrepancy" 
  "integer pixelsamples" [2048] 
```

## `bsdf`
This example modifies a material, aka "bsdf", to use a Mitsuba-specific model for rough plastic.

```
{
  "name": "cylinderMaterial",
  "broadType": "bsdf",
  "specificType": "roughplastic",
  "destination": "Mitsuba",
  "operation": "update",
  "properties": [
    {
      "name": "diffuseReflectance",
      "valueType": "spectrum",
      "value": "BlueRGB_scale0.70_Spectrum.spd"
    },
    {
      "name": "alpha",
      "valueType": "float",
      "value": "0.01"
    }
  ]
}
```

It would produce Mitsuba syntax like this:
```
<bsdf id="2_cylinderMaterial" type="roughplastic">
  <spectrum filename="resources/BlueRGB_scale0.70_Spectrum.spd" name="diffuseReflectance"/>
  <float name="alpha" value="0.01"/>
</bsdf>
```
