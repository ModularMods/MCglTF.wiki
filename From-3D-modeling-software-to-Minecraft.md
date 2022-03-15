_This is for 3D Content Artist, I assume you have already read the overview of glTF._
## Materials and Textures Preparation
Before you start creating or converting an exsisting model, you must know why MCglTF dose not use exsisting material properties defined by glTF specification.
1. Properties inside `materials` have a lots of different between glTF V1 and V2 specification.
2. Most shader pack only use **color map**, **normals map**, and **specular map** specially [defined by Optifne](https://github.com/sp614x/optifine/blob/master/OptiFineDoc/doc/shaders.txt).

So whether it is glTF V1 or glTF V2, you must define material properties inside `extras` of `materials`.
```json
"extras": {
	"baseColorTexture": {
		"index": 0,
	},
	"normalTexture": {
		"index": 0,
	},
	"specularTexture": {
		"index": 0,
	},
	"baseColorFactor": [1.0, 1.0, 1.0, 1.0],
	"doubleSided": false
}
```

Property | Description | Default Value
--- | --- | ---
baseColorTexture | The index of the texture for **color map** | If this property dosen't exist, #FFFFFFFF RGBA color will be supply
normalTexture | The index of the texture for **normal map** | If this property dosen't exist, #7F7FFFFF RGBA color will be supply
specularTexture | The index of the texture for **specular map** | If this property dosen't exist, #00000000 RGBA color will be supply
baseColorFactor | Tinting of the model, will be overrided if vertex color attribute is specified | [1.0, 1.0, 1.0, 1.0]
doubleSided | Whether the back face should be render | false

The usage for each RGBA channel in **normal map** and **specular map** are different depending on the shader pack in use.

#### Additional note
If your model will use normal maps, please read this [topic](https://bgolus.medium.com/generating-perfect-normal-maps-for-unity-f929e673fc57) to know more info about the format of the normal map and the tangents attribute for the model.
### BSL Shaders SEUS/Old PBR
| | color map | normal map | specular map
| --- | --- | --- | ---
| R | Albedo Red | Normal X | Glossiness
| G | Albedo Green | Normal Y | Metallic
| B | Albedo Blue | UNUSE | Emissive
| A | Opacity | Height | UNUSE

#### Normal map format
- **Orientation:** Direct3D Y-
- **MikkTSpace Bitangent Calculation:** per vertex

#### Texture conversion guide
- `Glossiness` is invert of `Roughness`.
- Normal texture in glTF specification is OpenGL Y+ orientation, so you need to invert green channel of normal textures from exsisting glTF model.
- `Height` **cannot be used** and leave that channel to 255, because MCglTF dose not support _Parallax Occlusion Mapping_ from this shader pack.
- Converting from glTF V2 emissive texture to emissive strength in blue channel of specular map is much trickier.
- 1. You need to knockout black area of original emissive texture, and cover it on color map.
- 2. Make the original emissive texture into black and white and then combines with specular map, this may takes some adjustment to make sure emissive strength is looking right.

#### Additional Note
If you are looking for a free image editor to do these RGBA channel handling, I recommend you to use [paint.NET](https://www.getpaint.net/) with [Modify Channels plugin](https://forums.getpaint.net/topic/110805-modify-channels-v111-2022-03-07/). As for adjust black and white conversion for emissive texture, you can try _Black and White+_ from [BoltBait's plugin](https://forums.getpaint.net/topic/113220-boltbaits-plugin-pack-for-pdn-v4212-and-beyond-updated-july-16-2020/).
## Convert Your Model to glTF
_(Coming Soon!)_
## ResourceLocation for External Images and Buffers Resource
_(Coming Soon!)_

