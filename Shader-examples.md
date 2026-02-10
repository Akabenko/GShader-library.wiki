# Shadow mapping
Here simple direction shadow mapping from sun position without filtering, Ortho projection. All LUA code here is `CLIENT` (`lua/autorun/client/my_shadows.lua`).

1. For now we can't write hardware shadowmaps ([#3067 request)](https://github.com/Facepunch/garrysmod-requests/issues/3067), so we create colored shadowmap.
```lua
local shadowmap_size = 4096
IMAGE_FORMAT_R32F = 27

local rt_shadowmap = GetRenderTargetEx( "_rt_MyShadowMap", shadowmap_size, shadowmap_size,
    RT_SIZE_LITERAL,
    MATERIAL_RT_DEPTH_ONLY,
    bit.bor(4, 8, 256, 512),
    0,
    IMAGE_FORMAT_R32F
)
```
***
2. Create shader to write ProjPosZ (Z-Buffer). Default [DepthWrite](https://wiki.facepunch.com/gmod/Shaders/DepthWrite) shader is good for Hardware shadowmaps (writting `DEPTH0`), but it not allow to use Ortho projection ([#2968 request](https://github.com/Facepunch/garrysmod-requests/issues/2968)) with `COLOR0`, thats why he store `ProjPosW` as `COLOR0`. `ProjPosW` is a perspective distortion. Ortho projection has no perspective distortion, thats why DepthWrite will force white screen, using ortho — number `1`.
<br>[Download](https://github.com/Akabenko/GShader-library/tree/main/shadersrc) `common_vs_fxc.h`, `common_fxc.h`, `common_pragmas.h`, `common_hlsl_cpp_consts.h`, `shader_constant_register_map.h`.
<br>`my_projposz_vs30.hlsl`:
```hlsl
#include "common_vs_fxc.h"

struct VS_INPUT
{
    float4 vPos                         : POSITION;
};

struct VS_OUTPUT
{
    float4 vProjPos_POSITION    : POSITION;
    float projPosZ              : TEXCOORD0;
};

VS_OUTPUT main( const VS_INPUT v )
{
    VS_OUTPUT o = ( VS_OUTPUT )0;
    float3 worldPos = mul4x3( v.vPos, cModel[0] );
    float4 vProjPos = mul( float4( worldPos, 1 ), cViewProj );
    o.vProjPos_POSITION = vProjPos;
    o.projPosZ = vProjPos.z; // just output vProjPosZ to pixel shader
    return o;
}
```
`my_projposz_ps30.hlsl`:
```hlsl
struct PS_INPUT
{
    float2 pPos		: VPOS;
    float projPosZ	: TEXCOORD0;
};

float4 main( PS_INPUT i ) :  COLOR0
{
    return float4( i.projPosZ, 0, 0, 1 ); // just output vProjPosZ to rendertarget
};
```
***
3. Create `my_z_buffer.vmt` material for writting `ProjPosZ`.

```c
screenspace_general
{
    "$pixshader"    "my_projposz_ps30"
    "$vertexshader" "my_projposz_vs30"
    "$my_flags2" "130" // 130s flags2 is minimal to draw model. otherwise they will be invibisle

    "<dx90"
    {
        $no_draw 1
    }

    Proxies
	{
		Equals
		{
			srcVar1			$my_flags2
			resultVar		$flags2
		}
	}
}
```
***
4. Render Scene. You can make it manual, using [NikNaks](https://github.com/Nak2/NikNaks/tree/main) or using [render.RenderView](https://wiki.facepunch.com/gmod/render.RenderView).
```lua
local mat_zbuffer = Material("my_z_buffer")

local cam_dist = 10500
local scale = 0.5 -- config
local ortho_scale = shadowmap_size * scale

local viewSetup = {
    znear = 0.01;
    zfar = 32768;
    ortho = {
        left = -ortho_scale;
        right = ortho_scale;
        bottom = ortho_scale;
        top = -ortho_scale;
    };
    origin = vector_origin;
    angles = angle_zero;
    bloomtone = false;
    dopostprocess = false;
    viewid = 6;
    drawviewer = true;
    drawviewmodel = false;
    x = 0; y = 0;
    w = shadowmap_size,
    h = shadowmap_size;
}

render.SetShadowsDisabled( true ) -- disable shadowcontroller shadows

hook.Add("PreRender", "MyShadowMapping", function()
    local sun_info = util.GetSunInfo()
    if !sun_info then return end
    local L = sun_info.direction

    local eyepos = EyePos()

    local sun_angle = L:Angle()
    local shadows_pitch = sun_angle.pitch
    local shadows_yaw = sun_angle.yaw
    local shadows_roll = sun_angle.roll
    local LookAt = Angle(shadows_pitch,shadows_yaw,shadows_roll)
    local ang = ( (eyepos - LookAt:Forward()) - eyepos):Angle()
    local sun_dir = ang:Forward()
    local pos = eyepos + (-sun_dir * cam_dist)

    viewSetup.origin = eyepos + (-sun_dir * cam_dist)
    viewSetup.angles = ang

    local ViewProj = shaderlib.GetViewProjOrthoMatrix( viewSetup )
    hook.Run( "PreDrawMyShadowMap", ViewProj, L )

    render.MaterialOverride( mat_zbuffer )
    render.BrushMaterialOverride( mat_zbuffer )
    render.ModelMaterialOverride( mat_zbuffer )
    render.WorldMaterialOverride( mat_zbuffer )

    render.PushRenderTarget(rt_shadowmap)
        render.Clear(255,0,0,0)
        render.ClearDepth()
        render.OverrideDepthEnable( true, true ) -- fix writing depth of screenspace_general
        render.RenderView( viewSetup )
        render.OverrideDepthEnable( false, false )
    render.PopRenderTarget()

    render.MaterialOverride()
    render.BrushMaterialOverride()
    render.ModelMaterialOverride()
    render.WorldMaterialOverride()
end)
```
***
5. Create shader of deferred shadowmapping.
<br>Download [common_octahedron_encoding.h](https://github.com/Akabenko/GShader-library/blob/main/shadersrc/common_octahedron_encoding.h)
<br>`myshadowmapping_ps30.hlsl`:
```hlsl
#include "common_octahedron_encoding.h"

sampler WorldPosBuffer      : register( s0 );
sampler NormalBuffer        : register( s1 );
sampler ShadowMapTex        : register( s2 );

const float3 L      : register( c0 );
const float g_bias  : register( c1 );

struct PS_INPUT
{
	float2 pPos                     : VPOS;
	float2 vTexCoord                : TEXCOORD0;
};

const float4x4 ShadowMatrix         : register( c11 );
static const float far_bias = 0.98; // 0.992

float4 main( PS_INPUT I ) : COLOR0
{
    float4 uv = float4(I.vTexCoord,0,0);

    float4 wpdepth = tex2Dlod(WorldPosBuffer, uv);
    float depth = wpdepth.a;

    if ( depth == 0.00025) discard; // avoid drawing shadows on sky

    float3 worldPos = 1/wpdepth.xyz;
    float3 N = Decode(tex2Dlod(NormalBuffer, uv).xy);
    float NDotL = saturate(dot(N, L)); // lighting by normals

    float4 projPos = mul( float4(worldPos, 1), ShadowMatrix );

    float2 shadowCoord = projPos.xy;
    if ( any( abs( shadowCoord ) >= far_bias) ) discard; // not draw shadows beyond the shadow map
    shadowCoord.y = -shadowCoord.y;
    shadowCoord = shadowCoord * 0.5 + 0.5;
    
    float shadowMap = tex2Dlod( ShadowMapTex, float4(shadowCoord, 0, 0) ).x;

    float shadows = (projPos.z - g_bias) > shadowMap ? 0 : 1;
    
    shadows *= NDotL;

    return float4(shadows.xxx,1);
};
```
***
6. Create `my_shadowmapping.vmt` material of deferred shadowmapping. You can use [screenspace_general](https://wiki.facepunch.com/gmod/Shaders/screenspace_general) or [screenspace_general_8tex](https://wiki.facepunch.com/gmod/Shaders/screenspace_general_8tex) for `x86-64`.
```c
screenspace_general
{
    "$pixshader"   "myshadowmapping_ps30"
    "$vertexshader" "pp_vs30" // default sm30 vertex shader from gshader library

    "$basetexture" "_rt_WPDepth"
    "$texture1"    "_rt_NormalsTangents"
    "$texture2"    "_rt_MyShadowMap"

    "<dx90"
    {
        $no_draw 1
    }
}
```
***
7. Draw shader of deferred shadowmapping.
```lua
local mat_shadowmapping = Material("my_shadowmapping")
local screentexture = render.GetScreenEffectTexture()

local g_bias = 0.00015
mat_shadowmapping:SetFloat( "$c1_x", g_bias )

hook.Add("PreDrawMyShadowMap", "MyShadowMapping", function( ViewProj, L )
    mat_shadowmapping:SetMatrix( "$viewprojmat", ViewProj )
    mat_shadowmapping:SetFloat( "$c0_x", L.x )
    mat_shadowmapping:SetFloat( "$c0_y", L.y )
    mat_shadowmapping:SetFloat( "$c0_z", L.z )
end)

local debug_mode = false

hook.Add("RenderScreenspaceEffects", "MyShadowMapping", function()
    render.UpdateScreenEffectTexture()
    render.CopyRenderTargetToTexture( screentexture )

    if !debug_mode then
        render.OverrideBlend( true, 2, 8, BLENDFUNC_ADD ) 
    end
    render.SetMaterial( mat_shadowmapping )
    render.DrawScreenQuad()
    render.OverrideBlend( false ) 
end)

local mat_debug = CreateMaterial("showz_shadowmap", "showz", { 
    ["$ALPHADEPTH"] = 0,
})
mat_debug:SetTexture("$BASETEXTURE", rt_shadowmap)
RunConsoleCommand("r_showz_power", 1)

local debug_scale = 0.2
hook.Add("HUDPaint", "MyShadowMapping", function()
    if !debug_mode then return end
    render.SetMaterial(mat_debug)
    render.DrawScreenQuadEx(0, 0, ScrW() * debug_scale, ScrW() * debug_scale)
end)

```

<details>
  <summary>Result:</summary>

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/516f6389-9752-4d8b-abd3-036260bf6701" />
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/43b55123-09bc-4744-9f31-ea932cea4af7" />
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/aace93b0-1df3-429f-aa9f-e743c19df9f1" />
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/973adb9f-cbc6-46f6-9a38-d58186d025ef" />
</details>


Bugs:
- Lack of alpha testing. Easy way to fix use Hardware Shadowmaps and second arg of `ModelMaterialOverride` ([request #2854](https://github.com/Facepunch/garrysmod-requests/issues/2854)) or build meshes manual, using NikNaks + code of alphatest for z-buffer shader. 
- Decals are written in the Z-Buffer. Need to write `COLOR0` as dummy texture and write `Z-Buffer` as `COLOR1`.
- Halos breaks shadowmap, drawed using `render.RenderView`. [request #2388](https://github.com/Facepunch/garrysmod/pull/2388). But you can override Halo function.
- Shadow draws on Fog. Use [_rt_BumpFog](https://github.com/Akabenko/GShader-library/wiki/RenderTargets#_rt_bumpfog) to avoid this.
- No shadow stabilisation (Lua).
- No shadows from 3d skybox.
- No treesway, basetexturetranfsorm support.

Once you've done all this, you can add shadow filtering like software PCF, PCSS, VSM, ESM, EVSM, MSM and more complex algorithms like CSM, RSM, Volumetric light.

# Post-process Snow
1. Make pixel shader:
```hlsl
#include "common_octahedron_encoding.h"

sampler WPDepth : register(s0);
sampler NTBuffer : register(s1);
sampler SnowTex : register(s2);

struct PS_IN {
    float2 ppos : VPOS;
    float tc0 : TEXCOORD0;
}

half4 main(PS_IN i) : COLOR0
{
    float4 texcoord = float4(i.tc0, 0, 0);
    float4 wpdepth = tex2Dlod(WPDepth, texcoord);
    float depth = wpdepth.a;
    if (depth == 0.00025) discard; // remove snow from sky
    float4 normals_tangents = tex2Dlod(NTBuffer, texcoord);
    float3 N = Decode(normals_tangents.xy);
    float3 worldPos = 1 / wpdepth.xyz;
    float2 snow_uv = worldPos.yz / 200;
    half3 snow = tex2D(SnowTex, snow_uv).rgb;
    return half4(snow,1);
}
```

2. Make material.

3. Draw shader.
```lua
local mat_snow = Material("pp/my_snow")

hook.Add("PreDrawEffects", "MySnow", function()
    render.SetMaterial(mat_snow)
    render.DrawScreenQuad()
end)
```