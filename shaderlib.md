### shaderlib.Draw3DScreenQuad()
Same as [render.DrawScreenQuad](https://wiki.facepunch.com/gmod/render.DrawScreenQuad), but it supports [Multiple Render Targets](https://learn.microsoft.com/en-us/windows/win32/direct3d9/multiple-render-targets), using [render.SetRenderTargetEx](https://wiki.facepunch.com/gmod/render.SetRenderTargetEx). 
```lua
local mat = Material("pp/snow") -- your material for deferred render (as post-process effect)

local rt_mask = GetRenderTargetEx("_rt_example_mask", ScrW(), ScrH(),
RT_SIZE_FULL_FRAME_BUFFER, MATERIAL_RT_DEPTH_NONE,
bit.bor(4, 8, 256, 512), 0, IMAGE_FORMAT_I8)

hook.Add("RenderScreenspaceEffects", "MRT_2D_Context", function()    
    render.SetRenderTargetEx(1, rt_mask) -- writes COLOR1 to rendertarget
    render.SetMaterial(mat)
    shaderlib.Draw3DScreenQuad()
    render.SetRenderTargetEx(1)
end )
```
HLSL example of using MRT: [wpn_out.h](https://github.com/Akabenko/GShader-library/blob/main/shadersrc/wpn_out.h#L36).
***
### [Matrix](https://wiki.facepunch.com/gmod/Global.Matrix) shaderlib.GetViewMatrix( [Vector](https://wiki.facepunch.com/gmod/Vector) pos, [Angle](https://wiki.facepunch.com/gmod/Angle) ang )
Return View matrix.
### [Matrix](https://wiki.facepunch.com/gmod/Global.Matrix) shaderlib.GetViewSpaceMatrix( [Vector](https://wiki.facepunch.com/gmod/Vector) pos, [Angle](https://wiki.facepunch.com/gmod/Angle) ang )
Return View matrix. Needed for Screen Space Normals. Same as `shaderlib.GetViewMatrix`, but used positive forward direction.
```cpp
float3x3 ViewMatrix : register(c11);
// main func:
float3 N_view = normalize(mul(worldNormals, ViewMatrix));
```
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/2dd4f277-07f9-4b0f-83eb-1e4f2162a140" />

***
### [Matrix](https://wiki.facepunch.com/gmod/Global.Matrix) shaderlib.GetProjMatrix( [table](https://wiki.facepunch.com/gmod/table) [viewSetup](https://wiki.facepunch.com/gmod/render.GetViewSetup) )
Return Projection matrix.
***
### [Matrix](https://wiki.facepunch.com/gmod/Global.Matrix) shaderlib.GetViewProjMatrix( [table](https://wiki.facepunch.com/gmod/table) [viewSetup](https://wiki.facepunch.com/gmod/render.GetViewSetup) )
Return View Projection matrix.
***
### [Matrix](https://wiki.facepunch.com/gmod/Global.Matrix) shaderlib.GetProjOrthoMartix( [number](https://wiki.facepunch.com/gmod/number) left, [number](https://wiki.facepunch.com/gmod/number) right, [number](https://wiki.facepunch.com/gmod/number) bottom, [number](https://wiki.facepunch.com/gmod/number) top, [number](https://wiki.facepunch.com/gmod/number) znear, [number](https://wiki.facepunch.com/gmod/number) zfar )
Return Ortho Projection matrix.
***
### [Matrix](https://wiki.facepunch.com/gmod/Global.Matrix) shaderlib.GetViewProjOrthoMatrix( [table](https://wiki.facepunch.com/gmod/table) [viewSetup](https://wiki.facepunch.com/gmod/render.GetViewSetup) )
Return Otho View Projection matrix.
***
### [table](https://wiki.facepunch.com/gmod/table) shaderlib.GetViewProjZ( [table](https://wiki.facepunch.com/gmod/table) [viewSetup](https://wiki.facepunch.com/gmod/render.GetViewSetup) )
Return [table](https://wiki.facepunch.com/gmod/table) as table with keys: `x`, `y`, `z`, `w`.
***
### [bool](https://wiki.facepunch.com/gmod/bool) shaderlib.CanDrawEffects( [table](https://wiki.facepunch.com/gmod/table) [viewSetup](https://wiki.facepunch.com/gmod/render.GetViewSetup) )
Check current viewid (allow only id 0 and id 4) and `GetRenderTarget()` name in blacklist table:
- `_rt_waterreflection`
- `_rt_waterrefraction`
- `arc9_gunscreen`
- `arc9_pipscope`
- `arc9_rtmat_spare`
- `arc9_cammat`
- `arccw_rtmat`
- `arccw_rtmat_cheap`
- `arccw_rtmat_spare`
- `tfa_rt_screeno_*`
***
### [table](https://wiki.facepunch.com/gmod/table) shaderlib.GetHeadlightEffect()<br>
Returns flashlight data of LocalPlayer.

<details>
  <summary>PrintTable result:</summary>

```cpp
["m_Color"]:
		["a"]	=	0
		["b"]	=	255
		["g"]	=	255
		["r"]	=	255
["m_FarZ"]	=	750
["m_NearZ"]	=	4.8
["m_bEnableShadows"]	=	true
["m_fConstantAtten"]	=	0
["m_fHorizontalFOVDegrees"]	=	45
["m_fLinearAtten"]	=	100
["m_fQuadraticAtten"]	=	0
["m_fVerticalFOVDegrees"]	=	30
["m_flShadowAtten"]	=	0.34999999403954
["m_flShadowDepthBias"]	=	0.0010000000474975
["m_flShadowMapResolution"]	=	4446
["m_flShadowSlopeScaleDepthBias"]	=	2
["m_nSpotlightTextureFrame"]	=	0
["m_pSpotlightTexture"]	=	Texture [effects/flashlight001]
["m_quatOrientation"]	=	8.471 -149.509 0.000
["m_vecLightOrigin"]	=	-2715.422607 -1528.729980 -99.547180
```

</details>

***
### [ITexture](https://wiki.facepunch.com/gmod/ITexture) shaderlib.CreateLUT( [string](https://wiki.facepunch.com/gmod/string) name, [number](https://wiki.facepunch.com/gmod/number) w, [number](https://wiki.facepunch.com/gmod/number) h, [IMAGE_FORMAT](https://wiki.facepunch.com/gmod/Enums/IMAGE_FORMAT) format )
Create a LUT texture, format arg is optional. By default used `IMAGE_FORMAT_RGBA32323232F`, but you can use `IMAGE_FORMAT_RGBA16161616F`. This function clear rendertarget of Lut on creating by setting black colors. Thats why alpha channel is white on creating.

### shaderlib.WritePixel( [ITexture](https://wiki.facepunch.com/gmod/ITexture) lut, [number](https://wiki.facepunch.com/gmod/number) x, [number](https://wiki.facepunch.com/gmod/number) y, [Color](https://wiki.facepunch.com/gmod/Color) color )
### shaderlib.WritePixel( [ITexture](https://wiki.facepunch.com/gmod/ITexture) lut, [number](https://wiki.facepunch.com/gmod/number) x, [number](https://wiki.facepunch.com/gmod/number) y, [number](https://wiki.facepunch.com/gmod/number) r, [number](https://wiki.facepunch.com/gmod/number) g, [number](https://wiki.facepunch.com/gmod/number) b, [number](https://wiki.facepunch.com/gmod/number) a )
Allow to write float numbers on input pixel. Useful to store light data — position, colors, lightAtten.
<br>Example:
```lua
local lut = shaderlib.CreateLUT("_rt_LUT_custom", 8, 16)

for x = 0,lut:Width() do
	for y = 0,lut:Height() do
		local color = Color(math.Rand(0, 0.3123), math.Rand(0, 0.333), math.Rand(0, 434.3123), math.Rand(0, 0.231)
		shaderlib.WritePixel(lut, x, y, color)
	end
end
```
<img width="590" height="760" alt="image" src="https://github.com/user-attachments/assets/1e052d40-7811-45d8-8e1f-3f13b8841a63" />

