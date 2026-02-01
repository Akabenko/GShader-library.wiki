# Shadowmapping
Here simple shadowmapping from sun position without filtering, Ortho projection.

1. For now we can't write hardware shadowmaps ([#3067 request)](https://github.com/Facepunch/garrysmod-requests/issues/3067), so we create colored shadowmap.
```lua
local shadowmap_size = 2048 -- 4096
GetRenderTargetEx( "_rt_MyShadowMap, ScrW(), ScrH(),
    RT_SIZE_LITERAL,
    MATERIAL_RT_DEPTH_ONLY,
    bit.bor(4, 8, 256, 512),
    0,
    IMAGE_FORMAT_R32F
)
```

2. Create shader to write ProjPosZ (Z-Buffer). Default [DepthWrite](https://wiki.facepunch.com/gmod/Shaders/DepthWrite) shader not allow to use Ortho projection [#2968 request](https://github.com/Facepunch/garrysmod-requests/issues/2968), thats why he store ProjPosW. This is perspective distortion. Ortho projection has no perspective distortion, thats why DepthWrite will force white screen, using ortho — number `1`.



