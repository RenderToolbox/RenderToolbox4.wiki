The RenderToolbox "mappings file" connects the 3D scene constants and variables specified in the [[conditions file|Conditions File Format]].  It allows the user to introduce new kinds of values into the scene, including sampled spectra and values that are renderer-specific.

The mappings file is [JSON](http://www.json.org/).  Each "mapping" is a JSON object, and the whole file contains an array of these objects.

# Example: ColorChecker Dragon
Let's start with an example.  Here is the complete mappings file used in the [[Dragon]] example scene.

```
[
	{
		"name": "LightX",
		"broadType": "meshes",
		"operation": "blessAsAreaLight",
		"properties": {
			"name": "intensity",
			"valueType": "spectrum",
			"value": "D65.spd"
		}
	},
	{
		"name": "LightY",
		"broadType": "meshes",
		"operation": "blessAsAreaLight",
		"properties": {
			"name": "intensity",
			"valueType": "spectrum",
			"value": "D65.spd"
		}
	},
	{
		"name": "ReflectorMaterial",
		"broadType": "materials",
		"specificType": "matte",
		"operation": "update",
		"properties": {
			"name": "diffuseReflectance",
			"valueType": "spectrum",
			"value": "300:1.0 800:1.0"
		}
	},
	{
		"name": "WallMaterial",
		"broadType": "materials",
		"specificType": "matte",
		"operation": "update",
		"properties": {
			"name": "diffuseReflectance",
			"valueType": "spectrum",
			"value": "300:0.75 800:0.75"
		}
	},
	{
		"name": "FloorMaterial",
		"broadType": "materials",
		"specificType": "matte",
		"operation": "update",
		"properties": {
			"name": "diffuseReflectance",
			"valueType": "spectrum",
			"value": "300:0.5 800:0.5"
		}
	},
	{
		"name": "DragonMaterial",
		"broadType": "materials",
		"specificType": "matte",
		"operation": "update",
		"properties": {
			"name": "diffuseReflectance",
			"valueType": "spectrum",
			"value": "(dragonColor)"
		}
	}
]
```

# Mapping Fields
Here's specific documentation for each field of a mappings object.

# JSON or Struct Array
Mappings files are stored as JSON because it's a convenient, machine-and-human-readable way to store data.

Under the hood, RenderToolbox reads the JSON into a Matlab struct array using [jsonlab](https://github.com/fangq/jsonlab).  jsonlab is a great utility that you might want to use with or without RenderToolbox.

