### PostBumpDraw()
Works in [PreDrawEffects](https://wiki.facepunch.com/gmod/GM:PreDrawEffects) hook after [_rt_Bump](https://github.com/Akabenko/GShader-library/wiki/RenderTargets#_rt_bump) drawing. Use it if you want to use [_rt_Bump](https://github.com/Akabenko/GShader-library/wiki/RenderTargets#_rt_bump) on your shader.

### PreDrawReconstruction()
This hook used for drawing 3D skybox support for depth buffer. `*DrawReconstruction` hooks not works on TFA scopes and they have check using [shaderlib.CanDrawEffects](https://github.com/Akabenko/GShader-library/wiki/shaderlib#bool-shaderlibcandraweffects-table-viewsetup-). To avoid draw shader on water reflection or 3D scopes. Called from [GM:PostDrawOpaqueRenderables](https://wiki.facepunch.com/gmod/GM:PostDrawOpaqueRenderables).

### PostDrawReconstruction([table](https://wiki.facepunch.com/gmod/Beginner_Tutorial_Tables#whataretables) [viewSetup](https://wiki.facepunch.com/gmod/render.GetViewSetup))
Called from [GM:PostDrawOpaqueRenderables](https://wiki.facepunch.com/gmod/GM:PostDrawOpaqueRenderables) after drawing of Reconstruction.

### PostDrawReconstructionPreEffects([table](https://wiki.facepunch.com/gmod/Beginner_Tutorial_Tables#whataretables) [viewSetup](https://wiki.facepunch.com/gmod/render.GetViewSetup))
Use this hook for drawing deffered Snow shader or dirt shader on world.

### PostDrawReconstructionLighting([table](https://wiki.facepunch.com/gmod/Beginner_Tutorial_Tables#whataretables) [viewSetup](https://wiki.facepunch.com/gmod/render.GetViewSetup))
Use this hook to Draw CSM, custom lighting.

### PostDrawReconstructionEffects([table](https://wiki.facepunch.com/gmod/Beginner_Tutorial_Tables#whataretables) [viewSetup](https://wiki.facepunch.com/gmod/render.GetViewSetup))
Use this hook for pp effects, worked after lighting. Like SSAO or SSSS.

But anyway you can use any default hook of [Render Order](https://wiki.facepunch.com/gmod/Render_Order).