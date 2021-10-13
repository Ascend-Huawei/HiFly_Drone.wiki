## HiFly Quick Start

> NOTE: this guide assumes you've followed the steps from the README.md and have installed the project's dependence as well as establishing network connection from 200DK to the drone using a wireless router.

### Manual Drone Control
This section highlights in point form the steps to manually control the drone using the Atlas 200 DK. The manual drone control is a multi-threading module developed by Hardys Jin.
1. Navigate to the project directory (HiFly_Drones) and activate the virtual environment <br>
`cd HiFly_Drones && source venv/bin/activate`
2. From the [Release Page](), download one of the assets .om file (offline models) and store it in the `HiFly_Drone/model` subdirectory. 
3. Run the project and choose the model you saved on the command prompt. <br>
`python3 main.py`

Explanation: The manual control function is located in `src/uav_utils.py`. It is invoked by the `LiveRunner` class in `RunLive.py` to give the user the option to manually control the drone. We spawn a `LiveRunner` instance to handle video stream, camera capture, acl inference when calling the `main.py` to run live experiments.


 