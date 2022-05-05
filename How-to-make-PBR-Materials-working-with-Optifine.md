*This is for everyone. Modder that used PBR materials for glTF models, should inform their users to watch this tutorial.*
## Download and Install Optifine
https://optifine.net/downloads

Double click downloaded Optifine .jar file to extract Optifine Mod into `mods` folder.

![optifine extract](https://user-images.githubusercontent.com/39574697/157254300-3703f568-d599-43a3-a5cf-fd888c810141.png)

Run Minecraft and close it to make `shaderpacks` folder exist in your Game Dir.

Choose one of the shaderpack list below, and put downloaded shaderpack into `shaderpacks` folder.
## BSL Shaders
https://bitslablab.com/bslshaders/

![Preview](https://user-images.githubusercontent.com/39574697/157256594-25b17d30-5061-4429-923a-a04331bf34b8.png)

Most BSL based shaderpack will work properly with MCglTF.

https://bitslablab.com/bslshaders/#extras

But there are still some steps need to do to make PBR Materials working.
### ~~Patch materialGbuffers.glsl~~
*__Update 2022/5/4:__ With the recent release of MCglTF which fix the compatibility issue Parallax Occlusion Mapping, you don't necessary need to apply this patch anymore.*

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
In Minecraft `Options`/`Video Settings`/`Shaders`, select the BSL shader pack and then click `Shader Options`.

![Shaders](https://user-images.githubusercontent.com/39574697/157254749-8d719fb9-4e31-495f-b921-df45d7ef805f.png)

In `Shader Options`/`Material`, **turn on** `Advanced Materials` and make sure the `Material Format` match the mod that dependent on MCglTF you used. (In most case **SEUS/Old PBR**)

![Material](https://user-images.githubusercontent.com/39574697/157255588-12a3b4da-a01f-487c-a6e1-d2829c047ee2.png)

Opitionally in `Normals & Parallax`, if you don't like Normal Map effect fade out when looking downward in first person, you can **turn off** `Normal Dampening`.

![Normal Dampening](https://user-images.githubusercontent.com/39574697/166855134-6020122f-b24b-4384-93d1-3f2b3e7375be.png)

Now it is done, enjoy the 3D models which provided by your Mod author that looked like it was coming from 3A Game.
## AstraLex Shaders (BSL Edit)
https://lextermina7.wixsite.com/astralex

![Preview](https://user-images.githubusercontent.com/39574697/166855257-b14e24a6-f6a7-4522-9502-3a86a16f78e7.png)
### Shader Setting
In Minecraft `Options`/`Video Settings`/`Shaders`, select the AstraLex Shaders pack and then click `Shader Options`.

![Shaders](https://user-images.githubusercontent.com/39574697/166855331-bfd8070d-9d34-496a-9dde-d50a56894989.png)

In `Shader Options`/`Advanced Materials`, make sure `Advanced Materials` is on and the `Material Format` match the mod that dependent on MCglTF you used. (In most case **Seus PBR (Old PBR)**)

![Material](https://user-images.githubusercontent.com/39574697/166855436-bdb3fe44-0494-4dde-b83f-13fbeee67b91.png)

Then navigate into `Reflections`, **turn on** `Specular Reflection` and `Rough Reflection`.

![Specular Reflections](https://user-images.githubusercontent.com/39574697/166855513-aa72cb76-9b6e-46bb-8a77-f24ccbf2b09e.png)
![Rough Reflections](https://user-images.githubusercontent.com/39574697/166855552-1f99090e-dc7d-48a0-a94f-63a9ce5a0188.png)

Opitionally in `Shader Options`/`Advanced Materials`, if you don't like Normal Map effect fade out when looking downward in first person, you can **turn off** `Normal Dampening`.

![Normal Dampening](https://user-images.githubusercontent.com/39574697/166855623-26094db3-933e-46e3-9747-17caa48a9476.png)

Now it is done, enjoy the 3D models which provided by your Mod author that looked like it was coming from 3A Game.
## Complementary Shaders
https://www.curseforge.com/minecraft/customization/complementary-shaders

![Preview](https://user-images.githubusercontent.com/39574697/166855706-d6f4d132-2633-4050-98c4-f646af087de7.png)
### Shader Setting
In Minecraft `Options`/`Video Settings`/`Shaders`, select the Complementary Shaders pack and then click `Shader Options`.

![Shaders](https://user-images.githubusercontent.com/39574697/166855758-b5a8df34-04d5-4d07-bb9a-45395cea57be.png)

In `Shader Options`, change `RP Support` to either `labPBR (RP Required)` or `SEUS PBR (RP Required)` based on the mod that dependent on MCglTF you used. (In most case **SEUS PBR (RP Required)**)

![Material](https://user-images.githubusercontent.com/39574697/166855878-f2973207-a5a8-48df-95c1-7feef1f6ee60.png)

Now it is done, enjoy the 3D models which provided by your Mod author that looked like it was coming from 3A Game.