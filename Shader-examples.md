# Shadowmapping
Here simple direction shadowmapping from sun position without filtering, Ortho projection. All LUA code here is `CLIENT` (`lua/autorun/client/my_shadows.lua`).

1. For now we can't write hardware shadowmaps ([#3067 request)](https://github.com/Facepunch/garrysmod-requests/issues/3067), so we create colored shadowmap.
```lua
local shadowmap_size = 2048 -- 4096
GetRenderTargetEx( "_rt_MyShadowMap", ScrW(), ScrH(),
    RT_SIZE_LITERAL,
    MATERIAL_RT_DEPTH_ONLY,
    bit.bor(4, 8, 256, 512), -- clamp texture by x, y, disable lods
    0,
    IMAGE_FORMAT_R32F
)
```
***
2. Create shader to write ProjPosZ (Z-Buffer). Default [DepthWrite](https://wiki.facepunch.com/gmod/Shaders/DepthWrite) shader is good for Hardware shadowmaps (writting `DEPTH0`), but it not allow to use Ortho projection ([#2968 request](https://github.com/Facepunch/garrysmod-requests/issues/2968)) with `COLOR0`, thats why he store `ProjPosW` as `COLOR0`. `ProjPosW` is a perspective distortion. Ortho projection has no perspective distortion, thats why DepthWrite will force white screen, using ortho — number `1`.
<br>[Download](https://github.com/Akabenko/GShader-library/tree/main/shadersrc) `common_vs_fxc.h`, `common_fxc.h`, `common_pragmas.h`, `common_hlsl_cpp_consts.h`, `shader_constant_register_map.h`.
`my_projposz_vs30.hlsl`:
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
local scale = 2 -- config
local ortho_scale = shadowmap_size * scale

local viewSetup = {
    znear = 0.01;
    zfar = 10500; -- 32768
    ortho = {
        left = -ortho_scale;
        right = ortho_scale;
        bottom = -ortho_scale;
        top = ortho_scale;
    };
    origin = vector_origin;
    angles = angle_zero;
}

hook.Add("PreRender", "MyShadowMapping", function()
    local sun_info = util.GetSunInfo()
    if !sun_info then return end
    local L = sun_info.direction

    local eyepos = EyePos()
    local sun_angle = direction:Angle()
    local shadows_pitch = sun_angle.pitch
    local shadows_yaw = sun_angle.yaw
    local shadows_roll = sun_angle.roll
    local LookAt = Angle(shadows_pitch,shadows_yaw,shadows_roll)
    local LookAt_dir = LookAt:Forward()
    viewSetup.angles = ( (eyepos - LookAt_dir ) - eyepos):Angle()
    viewSetup.origin = eyepos - LookAt_dir * cam_dist

    render.MaterialOverride( mat_zbuffer )
    render.BrushMaterialOverride( mat_zbuffer )
    render.ModelMaterialOverride( mat_zbuffer )
    render.WorldMaterialOverride( mat_zbuffer )
    
    local ViewProj = shaderlib.GetViewProjOrthoMatrix( viewSetup )
    hook.Run( "PreDrawMyShadowMap", ViewProj, L )

    render.OverrideDepthEnable( true, true ) -- fix writing depth of screenspace_general
    render.RenderView( viewSetup )
    render.OverrideDepthEnable( false, false )
    
    render.MaterialOverride()
    render.BrushMaterialOverride()
    render.ModelMaterialOverride()
    render.WorldMaterialOverride()
end)
```
***
5. Create shader of deferred shadowmapping.
<br>Download [common_octahedron_encoding.h](https://github.com/Akabenko/GShader-library/blob/main/shadersrc/common_octahedron_encoding.h)
`myshadowmapping_ps30.hlsl`:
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

const float3x4 ShadowMatrix         : register( c11 );
// ortho projection no has useful data in last row (LUA), column (HLSL)
// so we use float3x4 and not float4x4. pespective proj need float4x4
static const float far_bias = 0.98; // 0.992

half4 main( PS_INPUT I ) : COLOR0
{
    float4 uv = float4(I.vTexCoord,0,0);

    float4 wpdepth = tex2Dlod(WorldPosBuffer, uv);
    float depth = wpdepth.a;

    if ( depth == 0.00025) discard; // avoid drawing shadows on sky

    float3 worldPos = 1/wpdepth.xyz;
    float3 N = Decode(tex2Dlod(NormalBuffer, uv).xy);
    half NDotL = saturate(dot(N, L)); // lighting by normals

    float3 projPos = mul( float4(worldPos, 1), ShadowMatrix );

    float2 shadowCoord = projPos.xy;
    if( all( abs( shadowCoord ) <= far_bias) ) discard; // not draw shadows beyond the shadow map
    shadowCoord = shadowCoord * 0.5 * 0.5;

    float shadowMap = tex2Dlod( ShadowMapTex, float4(shadowCoord, 0, 0) ).x;

    half shadows = projPos.z + g_bias > shadowMap ? 0 : 1;

    shadows *= NDotL;

    return half4(shadows.xxx,1);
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

    "$c1_x"        "0.005" // bias value config
}
```
***
7. Draw shader of deferred shadowmapping.
```lua
local mat_shadowmapping = Material("my_shadowmapping")
local screentexture = render.GetScreenEffectTexture()

local g_bias = 0.005
mat_shadowmapping:SetFloat( "$c1_x", g_bias )

hook.Add("PreDrawMyShadowMap", "MyShadowMapping", function( ViewProj, L )
    mat_shadowmapping:SetMatrix( "$viewprojmat", ViewProj )
    mat_shadowmapping:SetFloat( "$c0_x", L.x )
    mat_shadowmapping:SetFloat( "$c0_y", L.y )
    mat_shadowmapping:SetFloat( "$c0_z", L.z )
end)

hook.Add("RenderScreenspaceEffects", "MyShadowMapping", function()
    render.UpdateScreenEffectTexture()
    render.CopyRenderTargetToTexture( screentexture )

    render.OverrideBlend( true, BLEND_ONE, BLEND_ONE, BLENDFUNC_ADD ) 
    render.SetMaterial( mat_shadowmapping )
    render.DrawScreenQuad()
    render.OverrideBlend( false ) 
end)
```

