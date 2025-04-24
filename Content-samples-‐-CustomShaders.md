This category contains sample as custom shader content.These shaders are integrated into STYLY for Vision Pro and can be reused.
However, please note that any changes made in Shader Graph will not be reflected.

# 360 Image to Portal
This is a shader that uses a 360-degree panorama image to create a portal effect.

## How to Use
* Prepare a panorama image in Equirectangular format.
* Import the image into Unity and set it as a Cubemap.
* Create an object (such as a circular Quad or plane) to apply the shader.
* Assign a material created with this shader to the portal object.

## Notes
* Set the max size of the texture to 1024. If the size exceeds this value, the content may fail to play properly.

![Protal](https://github.com/user-attachments/assets/42dcbead-e916-420e-bd37-896ac947d4fa)

Unity Scene: `CustomShaders/360ImageToPortal/360ImageToPortal`

[Try in app](https://spatial-layer.styly.cc/content/935b6a30-3dd2-4f5c-ac32-4acaa3c7b638)

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

Unity Pro license required: NO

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

[Try in app](https://spatial-layer.styly.cc/content/604ccb2f-f798-4ab4-8fa1-74213c21db45)

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

Unity Pro license required: NO
