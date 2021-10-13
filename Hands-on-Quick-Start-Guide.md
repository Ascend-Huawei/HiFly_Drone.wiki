## HiFly Quick Start

> NOTE: this guide assumes you've followed the steps from the README.md and have installed the project's dependence as well as establishing network connection from 200DK to the drone using a wireless router.

### Manual Drone Control
This section highlights in point form the steps to manually control the drone using the Atlas 200 DK. The manual drone control is a multi-threading module developed by Hardys Jin.
1. Navigate to the project directory (HiFly_Drones) and activate the virtual environment <br>
`cd HiFly_Drones && source venv/bin/activate`
2. From the [Release Page](https://github.com/Ascend-Huawei/HiFly_Drone/releases), download one of the assets .om file (offline models) and store it in the `HiFly_Drone/model` subdirectory.
3. Run the project - on the command prompt, choose the model (and it's category: classification, detection, etc.) and choose the manual control option. <br>
`python3 main.py`

Explanation: The manual control function is located in `src/uav_utils.py`. It is invoked by the `LiveRunner` class in `RunLive.py` to give the user the option to manually control the drone. We spawn a `LiveRunner` instance to handle video stream, camera capture, acl inference when calling the `main.py` to run live experiments.

### Sandbox environment
You can save the following script at the top level project directory to explore HiFly in a sandbox environment.

```
"""HiFly Sandbox Script
src/
    lib/                - Ascend Atlas library for ACL. Contains higher level wrapper for faster ACL execution (i.e. acl_resource.py) 
                        and modules for DVPP and camera/video input
    parallel/           - Multiprocessing ACL inference project utilizing other onboard resource to speed up inference time

    pid_controllers/    - Closed-loop drone visual servoing based on object detection  
    model_processors/   - Model object wrapper for inference
    utils/              - Menu function (ModuleSelector), Live drone demo (RunLive), platform config (params.py) and other utility functions
    inference_filters/  - swappable result filters for sequantial predictions
"""
import sys
sys.path.append("../src/")

from djitellopy import Tello
from utils.uav_utils import connect_uav, manual_control 
from utils.params import params
from utils.tools import load_model_processor

tello = connect_uav()

## To engage flight manually uncomment the line below
# manual_control(uav)

## Using ACL to load a model processor by passing in a model name
# model_processor_obj_detection = load_model_processor("face_detection")

```


 