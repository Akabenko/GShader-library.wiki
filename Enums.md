# IMAGE FORMATS
Image formats for all Branches.
| Image format | Value | Description |
|---|:---:|---|
| IMAGE_FORMAT_I8 | 5 | Grey scaled image format. |
| IMAGE_FORMAT_IA88 | 6 | Grey scaled image format with 8 bit alpha. |
| IMAGE_FORMAT_P8 | 7 | Paletted format (written using CPU). Perhaps the texture can be manually assembled bytes,<br>but it is not a fact that it wil work in the resource. Vtf Editor does not support saving in P8 format. |
| IMAGE_FORMAT_A8 | 8 | 8 bit alpha format. |
| IMAGE_FORMAT_BGR888_BLUESCREEEN | 9 |  |
| IMAGE_FORMAT_BGR888_BLUESCREEEN | 10 |  |
| IMAGE_FORMAT_DXT1 | 13 |  |
| IMAGE_FORMAT_DXT3 | 14 |  |
| IMAGE_FORMAT_DXT5 | 15 |  |
| IMAGE_FORMAT_BGRX8888 | 16 |  |
| IMAGE_FORMAT_BGR565 | 17 |  |
| IMAGE_FORMAT_BGRX5551 | 18 |  |
| IMAGE_FORMAT_BGRA4444 | 19 |  |
| IMAGE_FORMAT_DXT1_ONEBITALPHA | 20 |  |
| IMAGE_FORMAT_BGRA5551 | 21 |  |
| IMAGE_FORMAT_UV88 | 22 | DuDv map. |
| IMAGE_FORMAT_UVWQ8888 | 23 |  |
| IMAGE_FORMAT_UVLX8888 | 26 |  |
| IMAGE_FORMAT_R32F | 27 | Single-channel 32-bit floating point. Good choise for colored depth buffer. |
| IMAGE_FORMAT_RGB323232F | 28 | D3D9 does not have this format. |
| IMAGE_FORMAT_RGBA32323232F | 29 | Useful for storing WorldPos, also for Moment Shadow Mapping, Exponential Variance Shadow Mapping (EVSM4). |

### `x86-64` Image formats
Image formats from CS:GO.
| Image format | Value | Description |
|---|:---:|---|
| IMAGE_FORMAT_RG1616F | 30 |  |

### `main` Image formats.
Image formats from TF2 for `main` and `dev` Branches.
| Image format | Value | Description |
|---|:---:|---|
| IMAGE_FORMAT_NV_DST16 | 30 |  |


