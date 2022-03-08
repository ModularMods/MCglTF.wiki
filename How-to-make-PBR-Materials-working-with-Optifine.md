*This is for everyone. Modder that used PBR materials for glTF models, should inform their users to watch this tutorial.*
## Download and Install Optifine
https://optifine.net/downloads

Double click downloaded Optifine .jar file to extract Optifine Mod into `mods` folder.

![optifine extract](https://user-images.githubusercontent.com/39574697/157254300-3703f568-d599-43a3-a5cf-fd888c810141.png)

Run Minecraft and close it to make `shaderpacks` folder exist in your Game Dir.

Choose one of the shaderpack list below, and put downloaded shaderpack into `shaderpacks` folder.
## BSL Shaders
https://bitslablab.com/bslshaders/

![BSL Shaders preview](https://user-images.githubusercontent.com/39574697/157256594-25b17d30-5061-4429-923a-a04331bf34b8.png)

This is the currently known the shaderpack that work properly with MCglTF in most case.

But there are still some steps need to do to make PBR Materials working.
### Patch materialGbuffers.glsl
*This patch is based on **BSL v8.1.02.1**, future version of BSL Shaders may fix this issue.*

In this section, you need to use the Zip Archiver you familiar to fix `materialGbuffers.glsl`.

`materialGbuffers.glsl` is located at `shaders/lib/surface/` of BSL shaderpack zip file.

Extract `materialGbuffers.glsl` for editing as describe below with the desired text editor you prefered, and then put it back into the shaderpack zip file once finish.

*Replace this line*
```glsl
vec4 specularMap = texture2DGradARB(specular, newCoord, dcdx, dcdy);
```

*With these line*
```glsl
#ifdef PARALLAX
vec4 specularMap = texture2DGradARB(specular, newCoord, dcdx, dcdy);
#else
vec4 specularMap = texture2D(specular, texCoord);
#endif
```
***
*Replace this line*
```glsl
normalMap = texture2DGradARB(normals, newCoord, dcdx, dcdy).xyz * 2.0 - 1.0;
```
*With these line*
```glsl
#ifdef PARALLAX
normalMap = texture2DGradARB(normals, newCoord, dcdx, dcdy).xyz * 2.0 - 1.0;
#else
normalMap = texture2D(normals, texCoord).xyz * 2.0 - 1.0;
#endif
```
***
*Replace these line*
```glsl
ao = texture2DGradARB(normals, newCoord, dcdx, dcdy).z;

normalMap = vec3(texture2DGradARB(normals, newCoord, dcdx, dcdy).xy, 0.0) * 2.0 - 1.0;
```
*With these line*
```glsl
#ifdef PARALLAX
ao = texture2DGradARB(normals, newCoord, dcdx, dcdy).z;

normalMap = vec3(texture2DGradARB(normals, newCoord, dcdx, dcdy).xy, 0.0) * 2.0 - 1.0;
#else
ao = texture2D(normals, texCoord).z;

normalMap = vec3(texture2D(normals, texCoord).xy, 0.0) * 2.0 - 1.0;
#endif
```
***
What this patch done is preventing Normal Map and Specular Map got shifted and stretched even when `Parallax Occlusion Mapping` is **turn off**.
### Shader Setting
In Minecraft `Options`/`Video Settings`/`Shaders`, select the modified BSL shader pack edit by yourself and then click `Shader Options`.

![Shaders](https://user-images.githubusercontent.com/39574697/157254749-8d719fb9-4e31-495f-b921-df45d7ef805f.png)

In `Shader Options`/`Material`, **turn on** `Advanced Materials` and make sure the `Material Format` is **SEUS/Old PBR**.

![Material](https://user-images.githubusercontent.com/39574697/157255588-12a3b4da-a01f-487c-a6e1-d2829c047ee2.png)

Then navigate into `Normals & Parallax`, **turn off** `Parallax Occlusion Mapping`.

![Normals & Parallax](https://user-images.githubusercontent.com/39574697/157255710-f7ebbbfa-3e52-4772-a5ea-3bd499cadffb.png)

Opitionally in `Normals & Parallax`, if you don't like Normal Map effect fade out when looking downward in first person, you can **turn off** `Normal Dampening`.

![Normal Dampening](https://user-images.githubusercontent.com/39574697/157255932-91e16f7d-ba25-4415-ad99-6c6ad6c769a5.png)

Now it is done, enjoy the 3D models which provided by your Mod author that looked like it was coming from 3A Game.