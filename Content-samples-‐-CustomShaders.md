This category contains sample as custom shader content.These shaders are integrated into STYLY for Vision Pro and can be reused.
However, please note that any changes made in Shader Graph will not be reflected.

# Stereo

This is a shader for stereoscopic display of images or videos in Side-by-Side or Over-Under formats.
It also supports transparency through chroma keying.
* Display Adjustment: Disparity adjustment value.
* Horizontal / Vertical Fade: Amount of fade-out applied to edges.
* ChromaKey Color: Color used for masking.
* Hue Range: Select colors within this range from the input mask color.
* Fuzziness: Feathers the edges around the selection. Higher values result in a softer selection mask.

https://github.com/user-attachments/assets/aba7c907-dcef-4b12-a0dd-a5a9b414329b

Unity Scene: `CustomShaders/Stereo/Stereo ChromaKey`

[Try in app](https://spatial-layer.styly.cc/content/876cfdaf-505c-4e81-b8c0-0de0697068d9)

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

Unity Pro license required: NO
