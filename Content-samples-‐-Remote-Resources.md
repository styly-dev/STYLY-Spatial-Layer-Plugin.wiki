Samples for use of files on servers.

Folder of this category: `Remote Resources/`

# Online VRM avatar
Loads a sample girl avatar [VRM](https://vrm.dev/) 3D model by a URL into the content and attach an animation.

Unity Scene: `Remote Resources/Online VRM avatar/Online VRM avatar`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

Unity Pro license required: NO

# Online 3D model
Loads a sample machine glTF 3D model by a URL.

Unity Scene: `External Resources/Online 3D model/Online 3D model`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

Unity Pro license required: NO

# Online JSON
Loads a sample online [JSON](https://en.wikipedia.org/wiki/JSON) file which has list of image URLs and show the images and the titles. Please check the node graph implementation of VisualScripting for checking how to parse the JSON.

Unity Scene: `Remote Resources/Online JSON/Online JSON`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

Unity Pro license required: NO

# Online Music
Loads a sample online mp3 music file and plays it.

Unity Scene: `Remote Resources/Online Music/Online Music`

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

Unity Pro license required: NO

# Online Video
Loads a sample online mp4 video file and plays it.

https://github.com/user-attachments/assets/49c824aa-ab6f-4d68-9f39-e0185717ba2e

Unity Scene: `Remote Resources/Online Video/Online Video`

[Try in app](https://spatial-layer.styly.cc/content/482750fd-12d4-4a30-9c07-4353418d3eff)

Can you check behavior on tools?
| Unity Editor | visionOS simulator |
| ---- | ---- |
| ✅ | ✅ |

Unity Pro license required: NO

After you start the scene you will find the following scene structure

<img width="336" alt="image" src="https://github.com/user-attachments/assets/814fcfa7-9ebb-44ae-aa5e-67582dd432d5">

In this scene you will be able to find a cube that uses a video as a texture. This video can be hosted locally or passed as an online reference using an URL. 

To do this, select the `Cube` under `Play Video (Upload this prefab)` and the inspector window should like like the following image:

<img width="413" alt="image" src="https://github.com/user-attachments/assets/b536d380-6c7c-4388-a2b0-bbb3c430325c">

In the `Video Player` section you will find parameters that can be changed according to the prefab that you want to create. In order to change the video, please use the following two sections:

1. Source: Select if the video is hosted locally or online
2. URL: The reference to the video

With these changes the cube should be showing your selected video after you click the play button. Feel free to play with the other options to achieve a different result. When you are happy with the result, remember to upload the prefab to be able to use it.
