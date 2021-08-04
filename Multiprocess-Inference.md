# Smart Demo: Asynchronous and Parallel Inference

Uses multiprocessing to fully utilize the resources available on the Atlas 200 DK to make inference on live video stream and pre-record video.

---

**[System Recap](#system-recap)**<br>
**[Multiprocessing Implementations](#multiprocessing-implementations)**<br>
**[Asynchronous Inference System Diagram](#asyncinference-system)**<br>
**[Experimental Results](#experimental-results)**

### System Recap
Tello Drone streams video to the Edge, the Edge device makes inference on incoming frames and live-feed the results to Presenter Channel. This display on the Presenter Server is upper-bounded by the minimum of frame input rate, model inference rate, and result output rate. 

We have tested the frame input rate from Tello which is consistently around 30 fps and therefore should not be the bottleneck. The result output rate from the 200DK to Presenter Server is around 15-17 FPS, while this FPS is suboptimal this should not pose much of a problem. What remains to be the challenge is the model inference rate which varies depending on the model in question. 

Common approaches include using lighter models to reduce resource requirements. However, in this project, **we test to see if we can leverage multiprocessing to more efficiently utilize the AI Processors on the Atlas 200 DK (8 core ARM A55 CPU). This implementation shows that offloading inference to multiple AI Processors coupled with good data loading system design resulted in an improvement in feedback FPS for some models.**


## Multiprocessing Implementations

### Parallel Inference
This approach spawns a ModelProcessor object in each AI Processors and persists model object in memory. Incoming frames are then sent to different processors for inference. Under this approach we are **able to run multiple models in parallel through the use of different AI Processors, but note the display FPS is upper bounded by the model with the lowest inference rate**. [Demo video (DE + OD)](https://drive.google.com/file/d/1PUkFisR_LztfW_TYiyqiNPZMPnz3-iNb/view?usp=sharing)

### Asynchronous Inference
This approach uses a MultiProcessManager to manager storing and getting frames with Queue. Incoming frames are first put into queue and sent to ModelProcessors for inference. Frame is then dequeued once models from different processors have completed inference. Under this implementation, we were **able to increase the FPS for some models by utilizing AI Processor resources more intelligently** (inference only when you need to).

### AsyncInference System
![Asynchronous Inference System Diagram](https://github.com/Ascend-Huawei/HiFly_Drone/blob/main/.github/images/mpsampling.png)<br>
The Input Feeder has three methods of operation (Greedy, Conditional, and Auto/Manual Adjust). Frames are passed into Input Queue based on the type of operation and get sent to different Inference Processes thereafter. Inference results from the processors are then forwarded and aggregated in the Output Pool awaiting to be displayed by Output Displayer. 


## Experimental Results
The table below shows the FPS on four different models before and after the asynchronous inference implementation.

|      Model       |   Before Async-Inference (FPS) | After Async-Inference (FPS) |
|:----------------:|:------------------------------:|:---------------------------:|
| AdaBins indoor depth estimation | 1.7 | 4.1 |
| YOLOv3 Object Detection         | 8   | 8   |
| Hand Detection                  | 22  | 22  |
| Face Detection                  | 8   | 17  |



