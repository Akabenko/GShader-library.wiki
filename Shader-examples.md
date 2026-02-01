# Shadowmapping
Here simple shadowmapping without filtering from sun position, Ortho projection.

1. Render shadowmap.

```lua
local shadowmap_size = 2048 -- 4096
GetRenderTargetEx( "_rt_MyShadowMap, ScrW(), ScrH(),
     RT_SIZE_FULL_FRAME_BUFFER,
    --MATERIAL_RT_DEPTH_SEPARATE,
    MATERIAL_RT_DEPTH_NONE,
    bit.bor(4, 8, 256, 512, 32768, 65536),
    0,
    IMAGE_FORMAT_R32F
)
```

2. 
