### PostBumpDraw
Works on [PreDrawEffects](https://wiki.facepunch.com/gmod/GM:PreDrawEffects) hook after [_rt_Bump](https://github.com/Akabenko/GShader-library/wiki/RenderTargets#_rt_bump) drawing. Use it if you want to use [_rt_Bump](https://github.com/Akabenko/GShader-library/wiki/RenderTargets#_rt_bump) on your shader.

### PreDrawReconstruction
This hook used for drawing 3D skybox support for depth buffer.

### PostDrawReconstruction

### PostDrawReconstructionPreEffects
Use this hook for drawing deffered Snow shader or dirt shader on world.

### PostDrawReconstructionLighting
Use this hook to Draw CSM, custom lighting.

### PostDrawReconstructionEffects
Use this hook for pp effects, worked after lighting. Like SSAO or SSSS.

But anyway you can use any default hook of [Render Order](https://wiki.facepunch.com/gmod/Render_Order).