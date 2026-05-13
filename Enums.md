# IMAGE FORMATS
All additional Image formats for all Branches. Default image formats here: [Gmod wiki IMAGE_FORMAT](https://wiki.facepunch.com/gmod/Enums/IMAGE_FORMAT).
<br>Perhaps some formats will work when forcing the parameters of [Graphics Card Device IDs](https://gist.github.com/roalercon/51f13a387f3754615cce#file-graphics-card-device-ids):
<br>`-force_vendor_id 0x10DE` `-force_device_id 0x0200` `-tools`.<br>
Or on any DirectX or operating systems — Windows or Linux:
`+mat_dxlevel` `90`/`95`(`92`).
<br>More IDs: [Really old list of GPU PCI IDs](https://gist.github.com/aras-p/980567299587e9616bd05a5496d70bcb#file-gpu_ids-cpp-L31).

| Image format | Value | Description |
|---|:---:|---|
| IMAGE_FORMAT_I8 | 5 | Grey scaled image format. Useful for first pass of SSAO shader (without filtering by packed depth as weights). **Doesn't work correctly on Linux and Proton.** |
| IMAGE_FORMAT_IA88 | 6 | Grey scaled image format with 8 bit alpha. **Doesn't work correctly on Linux and Proton.** |
| IMAGE_FORMAT_P8 | 7 | Legacy format. Paletted format (written using CPU). Perhaps the texture can be manually assembled bytes,<br>Vtf Editor does **not support** saving in P8 format. Not avable for `POSIX`. |
| IMAGE_FORMAT_A8 | 8 | 8 bit alpha format. |
| IMAGE_FORMAT_BGR888_BLUESCREEEN | 9 | **.vtf** format. |
| IMAGE_FORMAT_BGR888_BLUESCREEEN | 10 | **.vtf** format. |
| IMAGE_FORMAT_DXT1 | 13 | **.vtf** format. |
| IMAGE_FORMAT_DXT3 | 14 | **.vtf** format. |
| IMAGE_FORMAT_DXT5 | 15 | **.vtf** format. |
| IMAGE_FORMAT_BGRX8888 | 16 | `X` means empty any `8` bit free layer. |
| IMAGE_FORMAT_BGR565 | 17 |  |
| IMAGE_FORMAT_BGRX5551 | 18 |  |
| IMAGE_FORMAT_BGRA4444 | 19 |  |
| IMAGE_FORMAT_DXT1_ONEBITALPHA | 20 | **.vtf** format. |
| IMAGE_FORMAT_BGRA5551 | 21 |  |
| IMAGE_FORMAT_UV88 | 22 | DuDv map. **.vtf** format. |
| IMAGE_FORMAT_UVWQ8888 | 23 | **.vtf** format. |
| IMAGE_FORMAT_UVLX8888 | 26 | **.vtf** format. |
| IMAGE_FORMAT_R32F | 27 | Single-channel 32-bit floating point. Good choise for colored depth buffer: [render.GetResolvedFullFrameDepth](https://wiki.facepunch.com/gmod/render.GetResolvedFullFrameDepth). Useful for vertex textures. |
| IMAGE_FORMAT_RGB323232F | 28 | D3D9 does **not have** this format. |
| IMAGE_FORMAT_RGBA32323232F | 29 | Useful for vertex textures, storing WorldPos, also for Moment Shadow Mapping, Exponential Variance Shadow Mapping (EVSM4). Useful for vertex textures. |

### `x86-64` Image formats
Image formats from CS:GO.
| Image format | Value | Description |
|---|:---:|---|
| IMAGE_FORMAT_RG1616F | 30 | Potentially works. Useful for vertex textures. `IMAGE_FORMAT_RG1616F` and `IMAGE_FORMAT_RG3232F` would be a great format for Variance Shadow Maps (VSM shadow filtering), as well as for Dual paraboloid point lights. Not avable for `POSIX`. <br>VSM layers:<br>`.R` - Depth<br>`.G` - Depth^2 |
| IMAGE_FORMAT_RG3232F | 31 | Not avable for `POSIX`. Useful for vertex textures. Potentially works: [#6716](https://github.com/Facepunch/garrysmod-issues/issues/6716). |
| IMAGE_FORMAT_RGBX8888 | 32 | Potentially works. Not avable for `POSIX`. |
| IMAGE_FORMAT_NV_NULL | 33 | Dummy format which takes no video memory. Used as dummy colored `pTexture` for writing `pDepthTexture`, using [C++ function from Source SDK 2013](https://github.com/ValveSoftware/source-sdk-2013/blob/7191ecc418e28974de8be3a863eebb16b974a7ef/src/public/materialsystem/imaterialsystem.h#L1461):<br>`virtual void PushRenderTargetAndViewport( ITexture *pTexture, ITexture *pDepthTexture, int nViewX, int nViewY, int nViewW, int nViewH ) = 0;`<br> It will break writing of `COLOR1-COLOR3`. If you need dummy format for writing Multiple Render Targets, use `IMAGE_FORMAT_I8` or `IMAGE_FORMAT_A8` as most cheapest. |
| IMAGE_FORMAT_ATI1N | 34 | Two-surface ATI1N **.vtf** format. |
| IMAGE_FORMAT_ATI2N | 35 | One-surface ATI2N / DXN format. **.vtf** texture format for bump texture. Third layer should be calculated from `.xy`, but `.z` layer is always white. So you can use it in custom shaders and calculate `.z` manual, using `HLSL`. This format used 3Dc block-based compression technique: [ATI Radeon X800 3Dc™ White Paper](https://web.archive.org/web/20051030091037/http://www.ati.com/products/radeonx800/3DcWhitePaper.pdf). |
| IMAGE_FORMAT_RGBA1010102 | 36 | 10 bit-per component render targets. Potentially works. Not avable for `POSIX`. |
| IMAGE_FORMAT_BGRA1010102 | 37 | Potentially works. Not avable for `POSIX`. |
| IMAGE_FORMAT_R16F | 38 | Potentially works. Useful for vertex textures. Not avable for `POSIX`. |
| IMAGE_FORMAT_D16 | 39 | Hardware 16 bit Depth texture format for shadow depth mapping. Texture used depth format can only be seen using [RenderDoc graphics debugger](https://renderdoc.org/). |
| IMAGE_FORMAT_D15S1 | 40 | Legact format. |
| IMAGE_FORMAT_D32 | 41 | Legact format. `D3DFMT_D32` is invalid DX9 format. Legact format. Potential analogue: `D3DFMT_D32F_LOCKABLE`. Great choice for hadrware shadow maps and CSM with Hardware PCF filtering. **But it not works.** So you can use `IMAGE_FORMAT_D24X8_SHADOW`. Not avable for `POSIX`. |
| IMAGE_FORMAT_D24S8 | 42 | Potentially works. ToGL. |
| IMAGE_FORMAT_LINEAR_D24S8 | 43 | Xbox format. |
| IMAGE_FORMAT_D24X8 | 44 | Potentially works. ToGL. |
| IMAGE_FORMAT_D24X4S4 | 45 | Legact format. |
| IMAGE_FORMAT_D24FS8 | 46 | Legact format. Potentially works for Intel UHD. `X360` format for shadowmaps. Should be visible as a colored rendertarget and used as a shadowmap. See [Advanced DX9 Capabilities for ATI Radeon Cards](https://swiborg.com/download/dev/pdf/(amd)-advanced-dx9-capabilities-for-ati-radeon-cards.pdf), chapter: *Depth Texture Formats: DF16 and DF24*.  |
| IMAGE_FORMAT_D16_SHADOW | 47 | Hardware depth format, used by ProjectTextures. Same as `IMAGE_FORMAT_D16`. AMD users can use `-forceatifetch4` CommandLine to force `DF16` (works bad). |
| IMAGE_FORMAT_D24X8_SHADOW | 48 | 24 bit depth, 8 bit stencil. For example you can upgrade ProjectTexture shadowmap from `IMAGE_FORMAT_D16_SHADOW` to `IMAGE_FORMAT_D24X8_SHADOW`.<br>`-tools` command line param force this format for shadowmaps. AMD users can use `-forceatifetch4` CommandLine to force `DF24` (works bad). |
| IMAGE_FORMAT_LINEAR_BGRX888 | 49 | LINEAR formats works only for Xbox. Supporting these specific formats as non-tiled for procedural cpu access. |
| IMAGE_FORMAT_LINEAR_RGBA8888 | 50 |  |
| IMAGE_FORMAT_LINEAR_ABGR8888 | 51 |  |
| IMAGE_FORMAT_LINEAR_ARGB8888 | 52 |  |
| IMAGE_FORMAT_LINEAR_BGRA8888 | 53 |  |
| IMAGE_FORMAT_LINEAR_RGB888 | 54 |  |
| IMAGE_FORMAT_LINEAR_BGR888 | 55 |  |
| IMAGE_FORMAT_LINEAR_BGRX5551 | 56 |  |
| IMAGE_FORMAT_LINEAR_I8 | 57 |  |
| IMAGE_FORMAT_LINEAR_RGBA16161616 | 58 |  |
| IMAGE_FORMAT_LINEAR_A8 | 59 |  |
| IMAGE_FORMAT_LINEAR_DXT1 | 60 |  |
| IMAGE_FORMAT_LINEAR_DXT3 | 61 |  |
| IMAGE_FORMAT_LINEAR_DXT5 | 62 |  |
| IMAGE_FORMAT_LE_BGRX8888 | 63 |  |
| IMAGE_FORMAT_LE_BGRA8888 | 64 |  |
| IMAGE_FORMAT_DXT1_RUNTIME | 65 |  |
| IMAGE_FORMAT_DXT5_RUNTIME | 66 |  |
| IMAGE_FORMAT_INTZ | 67 | 24-bit depth, 8-bit stencil. Allow to read Hardware Depth as Colored pixel texture.<br>You can override projectedtexture shadowmap D16, using this format and get visible image. See: [D3D9 GPU Hacks](https://aras-p.info/texts/D3D9GPUHacks.html). |

### `main` Image formats
Image formats from TF2 for `main` and `dev` Branches.
| Image format | Value | Description |
|---|:---:|---|
| IMAGE_FORMAT_NV_DST16 | 30 | Same as `IMAGE_FORMAT_D16` or `IMAGE_FORMAT_D16_SHADOW`. Hardware 16 bit Depth texture format for shadow depth mapping. Used in [ProjectedTexture](https://wiki.facepunch.com/gmod/Global.ProjectedTexture). |
| IMAGE_FORMAT_NV_DST24 | 31 | Same as `IMAGE_FORMAT_D24X8_SHADOW`. |
| IMAGE_FORMAT_NV_INTZ | 32 | Same as `IMAGE_FORMAT_INTZ`. |
| IMAGE_FORMAT_NV_RAWZ | 33 | Legact format. Only GeForce 6 and 7. |
| IMAGE_FORMAT_ATI_DST16 | 34 | `DF16`. ATI/AMD format (also works for Intel UHD). |
| IMAGE_FORMAT_ATI_DST24 | 35 | `DF24`, `Fetch 4`. ATI/AMD format (also works for Intel UHD). |
| IMAGE_FORMAT_NV_NULL | 36 |  |
| IMAGE_FORMAT_ATI1N | 37 |  |
| IMAGE_FORMAT_ATI2N | 38 |  |

<img width="1074" height="72" alt="image" src="https://github.com/user-attachments/assets/4e90bbe8-6911-497c-937f-0f3185d9d191" />

# Other boolean enums
Detecting of third party graphic software.
- **GSHADER**
- [**RESHADE**](https://github.com/crosire/reshade) — Reshade detection by reading `d3d9.dll`.
- [**DGVOODOO**](https://github.com/dege-diosg/dgVoodoo2) — detect by file `dgVoodoo.conf` check.
- [**DXVK**](https://github.com/doitsujin/DXVK) — Vulkan detection by reading `d3d9.dll`.
- **DXVK_VERSION**