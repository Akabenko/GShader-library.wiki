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
    render.Draw3DScreenQuad()
    render.SetRenderTargetEx(1)
end )
```
HLSL example of using MRT: [wpn_out.h](https://github.com/Akabenko/GShader-library/blob/main/shadersrc/wpn_out.h#L36).
