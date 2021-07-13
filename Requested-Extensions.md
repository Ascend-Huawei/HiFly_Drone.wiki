## 📓 Potential Areas for Contribution
Welcome to the list of requested extensions which contains the potential areas for contributions. We realize the importance of expanding the platform to cover a wider range of applications and enhance usability. We put together a list of interesting areas for contributions that we believe will improve the platform and are essential for more sophisticated drone applications in the future!

Legend of annotations:
| Label        | Description |
| ------------ |-------------|
|  ⏳          | not started |
|  💻         | on-going    |
|  🔍         | under review|
|  ✅         | completed   |


- **Object Tracking** - Multi-object Tracking enables the UAV to track object(s)-of-interest in a scene. Development in this direction creates room for features such as Follow-Me, which further open doors for applications in film-making and entertainment.Example of using object tracking can be: drone control based on tracking hand movement, or following a person-of-interest around in a crowded scene.
  - 💻 - hand tracking under development..

- **Obstacle Avoidance** - Obstacle avoidance is one of the key elements to enable autonomous flight and intelligent UAV. It is a hot topic for UAV because usages of obstacle avoidance intersect with many other applications. Currently we are exploring ways to perform this task based on monocular vision on the DJI Tello.

- **Point Feature Matching** - Given objects in aerial views are less limited by occlusion, we should be able to obtain a wider perspective with more information of the scene. Point feature matching is one channel worth investigating to make use of the additional information from the UAV.

- **UAV Control** - We are looking for ways to fine-tune interaction and communication with the UAV to provide a more seamless UAV control. This can be a way to replace manual keyboard control with an external controller or even signal-based control such as hand gesture or voice-control (not supported on Tello - but can be enabled on the 200DK with a RasPi microphone or camera). 
  - 💻 - closed-loop control under development

- **DataFeeder** - Inference task such as action recognition requires a sequence of frames to accurate classify a person's action often require some form of DataFeeder (class to handle the incoming streame and offloading of data). Methods such as discarding neighboring frames or using a sampler on data stream can be applied to reduce the latency issues from inference to display. We are open to ideas in this area!  

## 💡 Application Ideas
- 2D object detection combined with depth estimation to create a 3D mapping of the detected objects in the scene. 
- Hand gesture or movement based drone control
- Depth estimation to 3D scene reconstruction