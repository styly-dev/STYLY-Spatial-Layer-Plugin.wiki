This plugin has content sample scenes in `Assets/Samples-STYLY` folder.

Here's the list of samples

# Basic Samples
Very basic samples.

Folder of this category: `visionOS Basic Samples/`

## Bounded Volume
Bounded type of content is displayed in a limited area (width x height x thickness = 1m x 1m x 1m).
A sphere is lying in the volume. The red frame in the scene is not the content and just an indicator for the area boundaries.

Unity Scene: `visionOS Basic Samples/Bounded Volume/Simple Bounded Sample`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

# Get External Resources
Samples for use of files on servers.

Folder of this category: `Get External Resources/`

## Dance VRM avatar
Loads a sample girl avatar [VRM](https://vrm.dev/) 3D model by a URL into the content and attach an animation.

Unity Scene: `Get External Resources/Dance VRM avatar/Load and animate VRM avatar Sample`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

## Display Online 3D model
Loads a sample machine glTF 3D model by a URL.

Unity Scene: `Get External Resources/Display Online 3D model/Display Online 3D model Sample`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

## Load Online JSON
Loads a sample online [JSON](https://en.wikipedia.org/wiki/JSON) file which has list of image URLs and show the images and the titles. Please check the node graph implementation of VisualScripting for checking how to parse the JSON.

Unity Scene: `Get External Resources/Load Online JSON/Load Online JSON Sample`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

## Play Online Music
Loads a sample online mp3 music file and plays it.

Unity Scene: `Get External Resources/Play Online Music/Play Online Music Sample`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

## Play Online Video
Loads a sample online mp4 video file and plays it.

Unity Scene: `Get External Resources/Play Online Video/Play Online Video Sample`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

After you start the scene you will find the following scene structure

<img width="336" alt="image" src="https://github.com/user-attachments/assets/814fcfa7-9ebb-44ae-aa5e-67582dd432d5">

In this scene you will be able to find a cube that uses a video as a texture. This video can be hosted locally or passed as an online reference using an URL. 

To do this, select the `Cube` under `Play Video (Upload this prefab)` and the inspector window should like like the following image:

<img width="413" alt="image" src="https://github.com/user-attachments/assets/b536d380-6c7c-4388-a2b0-bbb3c430325c">

In the `Video Player` section you will find parameters that can be changed according to the prefab that you want to create. In order to change the video, please use the following two sections:

1. Source: Select if the video is hosted locally or online
2. URL: The reference to the video

With these changes the cube should be showing your selected video after you click the play button. Feel free to play with the other options to achieve a different result. When you are happy with the result, remember to upload the prefab to be able to use it.

# Hand Interactions
Samples for use of hand tracking features.
Folder of this category: `Hand Interactions/`

## Head and Hand tracker
A sample to attach objects to head and hands. Simple cubes and spheres will be on your hands and heads when you upload the sample content.

Unity Scene: `Hand Interactions/Head and Hand tracker/Head and Hand tracker Sample`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ❌ | ❌ |

# Spatial Recognition
This feature empowers your content with using surroundings.

Folder of this category: `Spatial Recognition/`

## Real Time Meshing with Color Material
Semi-transparent Yellow mesh of users' environment (floor, walls and physical objects) are automatically generated.

Unity Scene: `Spatial Recognition/Real Time Meshing/Real Time Meshing with Color Material Sample`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ❌ | ❌ |

## Real Time Meshing Occlusion and Collider
Transparent meshes are automatically generated and balls are rolls on floor, tables, etc.

Unity Scene: `Spatial Recognition/Real Time Meshing/Real Time Meshing Occlusion and Collider Sample`


Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ❌ | ❌ |