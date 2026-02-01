# [_rt_ResolvedFullFrameDepth](https://wiki.facepunch.com/gmod/render.GetResolvedFullFrameDepth)
This is colored `W-Buffer`. Typically, `Z-Buffer` is used. But Valve use unusual solution.<br>They output [i.vWorldPos_projPosZ.w / 4000](https://github.com/ValveSoftware/source-sdk-2013/blob/11a677c349b149b2f77184dc903e6bb17f8df69b/src/materialsystem/stdshaders/depthwrite_ps2x.fxc#L37) from [DepthWrite shader](https://wiki.facepunch.com/gmod/Shaders/DepthWrite). This will need to be taken into account when working with RayCasting or RayMarching.

<details>
  <summary>_rt_ResolvedFullFrameDepth screens</summary>

`IMAGE_FORMAT_RGBA8888` (default):<br>
<img width="590" height="760" alt="image" src="https://github.com/user-attachments/assets/0a05e3a5-afab-4e4c-b135-d72de64651aa" />
<br>`IMAGE_FORMAT_R32F` (upgrade):<br>
<img width="590" height="760" alt="image" src="https://github.com/user-attachments/assets/a203ae13-6791-4ff6-96e7-fae06e1d3bb2" />
</details>

RT Layers:
- `.R` `i.vWorldPos_projPosZ.w / 4000`

So we need to revoke this calculation to use `_rt_ResolvedFullFrameDepth` in shaders. And normalize this:
```hlsl
// your any custom shader
float projPosW = tex2Dlod(ResolvedDepthTex, float4(uv,0,0)).r  * 4000;
float depth = 1 / projPosW;
// or
float depth = 1 / tex2Dlod(ResolvedDepthTex, float4(uv,0,0)).r / 4000; // same calculation
```
You will make it every time if you want to use `_rt_ResolvedFullFrameDepth` as depth buffer in shaders.

By default `_rt_ResolvedFullFrameDepth` has `IMAGE_FORMAT_RGBA8888`. GShader library makes upgrade to `IMAGE_FORMAT_R32F` to avoid banding:
```lua
GetRenderTargetEx( render.GetResolvedFullFrameDepth():GetName(), ScrW(), ScrH(),
    RT_SIZE_FULL_FRAME_BUFFER,
    MATERIAL_RT_DEPTH_NONE,
    bit.bor(4, 8, 256, 512, 32768, 65536),
    0,
    IMAGE_FORMAT_R32F
)
```
Every rendertarget can be can be overwritten. But only one time. It works for Source SDK 2013 too.
<br>Returning `true` of [GM:NeedsDepthPass()](https://wiki.facepunch.com/gmod/GM:NeedsDepthPass) force to make double render of scene and write `W-Buffer`:
```lua
hook.Add("NeedsDepthPass", "shaderlib", function() return true end)
```
Sky detection:
Without normalizing of resolved depth sky is a:
```hlsl
bool sky = depth == 1;
```
But this not means, that `1` is last value of depth buffer. After `1` here other numbers: `1.1`, `1.2`, `2`, `3`, `4`, `5` ... etc. Thats why we normalized this buffer.
# `_rt_WPDepth`
This is rendertarget with stored `WorldPos` and normalized `W-Buffer`, taken from `_rt_ResolvedFullFrameDepth`. `IMAGE_FORMAT_RGBA32323232F`.
WorldPos reconstructed from `_rt_ResolvedFullFrameDepth`, using ViewProj Matrix: [shaderlib.GetProjMatrix](https://github.com/Akabenko/GShader-library/wiki/shaderlib/#matrix-shaderlibgetprojmatrix-table-viewsetup-) * [shaderlib.GetViewMatrix](https://github.com/Akabenko/GShader-library/wiki/shaderlib/#matrix-shaderlibgetviewmatrix-vector-pos-angle-ang-) (but without [EyePos](https://github.com/Akabenko/GShader-library/blob/main/lua/autorun/client/worldpos.lua#L115)).

<details>
  <summary>_rt_WPDepth screens</summary>

<img width="590" height="760" alt="image" src="https://github.com/user-attachments/assets/1adc6563-0891-4ebd-91e4-5e22b9cab8b1" />
</details>


RT Layers:
- `.XYZ`: `1 / worldPos` — Packed WorldPos.
- `.W`: `1 / tex2Dlod(ResolvedDepthTex, float4(uv,0,0)).r / 4000` — Normalized `ProjPosW`.
<br>This rt supports 3D SkyBox by parsing and building meshes, using [NikNaks](https://github.com/Nak2/NikNaks/tree/main).

So you should to unpack `worldPos` if u want to use it:
```hlsl
float4 wpdepth = tex2Dlod(ResolvedDepthTex, float4(uv,0,0));
float3 worldPos = 1 / wpdepth.xyz;
float depth = wpdepth.a;
```
Sky detection. Later sky was `depth == 1`. But after normalizing, this value shifted: `1 / 1 / 4000 = 0.00025`. So:
```hlsl
bool sky = depth == 0.00025;
```
# `_rt_NormalsTangents`
This rt store packed reconstructed `WorldNormals` and packed reconstructed `Tangents` and `sign`. Reconstruction based on `_rt_WPDepth`.
- `WorldNormals` packed using [Octahedron normal vector encoding](https://knarkowicz.wordpress.com/2014/04/16/octahedron-normal-vector-encoding/).
- `Tangents` packed using [Diamond Encoding](https://www.jeremyong.com/graphics/2023/01/09/tangent-spaces-and-diamond-encoding/).

GShader library allow to select to user:
<br>Method of reconstruction:
- Simple (using [ddx](https://learn.microsoft.com/ru-ru/windows/win32/direct3dhlsl/dx-graphics-hlsl-ddx), [ddy](https://learn.microsoft.com/ru-ru/windows/win32/direct3dhlsl/dx-graphics-hlsl-ddy))
- 3TAP of `tex2Dlod`
- 4TAP of `tex2Dlod`
- [Improved](https://wickedengine.net/2019/09/improved-normal-reconstruction-from-depth/)
- [Accurate](https://atyuwen.github.io/posts/normal-reconstruction/)

`IMAGE_FORMAT`:
- `IMAGE_FORMAT_RGB888` — `Sign` will be lost.
- `IMAGE_FORMAT_RGBA16161616F`
- `IMAGE_FORMAT_RGBA32323232F`

RT Layers:
- `.XY` — Encoded reconstructed `WorldNormals.xyz`.
- `.Z` — Encoded reconstructed `Tangent.xyz`.
- `.W` — Sign for Tangent: `-1` or `1`.

<details>
  <summary>_rt_NormalsTangents screens</summary>

Packed:<br>
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/61017b76-9c59-4512-97de-7f2c4a022f7c" />
Unpacked WorldNormals:<br>
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/a3f197cc-0145-4a67-8157-c21a66984e2c" />
Unpacked Tangents:<br>
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/9ce0e74f-a236-4c80-8ca1-9b7e48bbe5a0" />
</details>



So you need to include this files to use decoding functions:
- [common_octahedron_encoding.h](https://github.com/Akabenko/GShader-library/blob/main/shadersrc/common_octahedron_encoding.h)
- [common_diamond_encoding.h](https://github.com/Akabenko/GShader-library/blob/main/shadersrc/common_diamond_encoding.h)

Sample of using `_rt_NormalsTangents`:
```hlsl
#include "common_octahedron_encoding.h"
#include "common_diamond_encoding.h"
// your shader
float4 normals_tangets = tex2Dlod(NormalTangentBuffer,float4(uv,0,0));
float flipSign = normals_tangets.a;
float3 worldNormal = Decode(normals_tangets.xy);
float3 tangents = decode_tangent(worldNormal, normals_tangets.z);
float3 binormals = normalize(cross(worldNormal,tangents))* flipSign;
float3x3 TBN = float3x3(tangents, binormals, worldNormal);
```

Flaws:<br>
Reconstructed WorldNormals lost smooth of geometry. This will be an obstacle to creating shaders for you. For example, I only had to do Screen Space Reflection (SSR) for brushes because they rarely have smooth, but not for displacements or models. Otherwise, the `SSR` would have a "broken glass" effect. Therefore, I propose to derive `WorldNormals` with `Depth` from [SSAO_DepthPass()](https://github.com/ValveSoftware/source-sdk-2013/blob/11a677c349b149b2f77184dc903e6bb17f8df69b/src/game/client/viewrender.cpp#L5576), using [Multiple Render Targets (Direct3D 9)](https://learn.microsoft.com/en-us/windows/win32/direct3d9/multiple-render-targets). [#2999 request](https://github.com/Facepunch/garrysmod-requests/issues/2999).
# `_rt_BumpFog`
This rt store reconstructed bumps from scene, using Lumination of [_rt_FrameBuffer](https://wiki.facepunch.com/gmod/render.GetScreenEffectTexture); and fog mask. `IMAGE_FORMAT_RGBA8888`.

<details>
  <summary>_rt_BumpFog screens</summary>

<img width="590" height="760" alt="image" src="https://github.com/user-attachments/assets/6be680a6-f0d0-4f38-adbf-34774f05c662" />
</details>



RT Layers:
- `.XYZ` — Reconstructed bumps.
- `.W` — Inversed Fog.

You can use this rendertarget to remove your shader effect from Fog. But you can calculate Fog manual for this, if you want.