# Overview

* `Goal 1`: Implement Waypoint Updater. Publish waypoints without taking into account traffic lights and obstacles
* `Goal 2`: Implement DBW_Node . Those waypoints are read by `waypoint follower` which publishes `/twist_cmd`. Our goal is to take those  `twist commands` and use `controllers` to provide throttle brake and steering. 
* `Goal 3`: Implement Traffic Red Lights Detection and publish results to `/traffic_waypoint` 
* `Goal 4`: Finalize Waypoint Updater. Read the `/traffic_waypoint` generated in Goal 3 and implement a callback function `traffic_cb` to react to upcoming traffic red lights



# Details

## Goal 1: Waypoint Updater Node

**FINAL GOAL:** to publish a fixed number of waypoints ahead of the vehicle with the correct target velocities, depending on traffic lights and obstacles


First step

* Subscribe to:
    * /base_waypoints
        * msg_type: Lane (`<path_to_project_repo>/ros/src/styx_msgs/msg/`)
    * /current_pose
        * msg_type: Lane (`<path_to_project_repo>/ros/src/styx_msgs/msg/`)
* Publish:
    * final_waypoints
        * msg_type: Lane (`<path_to_project_repo>/ros/src/styx_msgs/msg/`)
        * The first waypoint in the list should be the first waypoint that is ahead of the car
        * The number of waypoints ahead of the vehicle that should be included in the list is provided by the `LOOKAHEAD_WPS` variable in `waypoint_updater.py`


### Lane Message

**Short Description:**

```
    std_msgs/Header header
    styx_msgs/Waypoint[] waypoints
        geometry_msgs/PoseStamped pose
            std_msgs/Header header
            geometry_msgs/Pose pose
                geometry_msgs/Point position
                geometry_msgs/Quaternion orientation
        geometry_msgs/TwistStamped twist
            std_msgs/Header header
            geometry_msgs/Twist twist
                geometry_msgs/Vector3 linear
                geometry_msgs/Vector3 angular
```

**Expanded Description:**

```
    std_msgs/Header header
        uint32 seq
        time stamp
        string frame_id
    styx_msgs/Waypoint[] waypoints
        geometry_msgs/PoseStamped pose
            std_msgs/Header header
                uint32 seq
                time stamp
                string frame_id
            geometry_msgs/Pose pose
                geometry_msgs/Point position
                    float64 x
                    float64 y
                    float64 z
                geometry_msgs/Quaternion orientation
                    float64 x
                    float64 y
                    float64 z
                    float64 w
        geometry_msgs/TwistStamped twist
            std_msgs/Header header
                uint32 seq
                time stamp
                string frame_id
            geometry_msgs/Twist twist
                geometry_msgs/Vector3 linear
                    float64 x
                    float64 y
                    float64 z
                geometry_msgs/Vector3 angular
                    float64 x
                    float64 y
                    float64 z
```

**Example:** `lane_message[waypoint_index].pose.pose.position.x`

## Goal 2: DBW_Node Implementation

DBW is abbreviation for Drive By Wire

Basic Steps:

* Subscribe to `twist_cmd` and read twist commands produced by waypoint follower
    * Implement in `dbw_node.py`
* Implement controller to provide appropriate `throttle`, `brake` and `steering` commands
    * Implement in `twist_controller.py` , using `pid.py`, `lowpass.py` and `yaw_controller`
* Since a safety driver may take control of the car during testing, `you should not assume` that the car is always following your commands. If a safety driver does take over, your PID controller will mistakenly `accumulate error`, so you will need to be mindful of `DBW status`. The DBW status can be found by subscribing to `/vehicle/dbw_enabled`.
* In the simulator `DBW_status` is always enabled
* Code to implement is found in package `path_to_project_repo>/ros/src/twist_controller`

## Goal 3: Traffic Lights Implementation

Basic Steps:

* Subscribe to `/current_pose` and `/base_waypoints` to understand where the vehicle is in the world
* Determine which traffic Lights are nearby based on their permanent location in the map (`traffic_light_config`)
* Use `/camera/image_raw` to determine the color of the light
* Publish the location of any upcoming red lights to `/traffic_waypoint`

Files associated 

* `tl_classifier.py`: This file contains the TLClassifier class. You can use this class to implement traffic light classification. For example, the get_classification method can take a camera image as input and return an ID corresponding to the color state of the traffic light in the image. Note that it is not required for you to use this class. It only exists to help you break down the classification problem into more manageable chunks.
* `tl_detector.py` : This python file `processes` the incoming traffic light data and camera images. It `uses` the light classifier to get a color prediction, and `publishes` the location of any upcoming red lights.
* `traffic_light_config`: This config file contains information about the camera (such as focal length) and the 3D position of the traffic lights in world coordinates. These values will change when your project is tested on the Udacity self-driving car.

* `Helper Tool in the Simulator` : In order to help you acquire an accurate ground truth data source for the traffic light classifier, the Udacity simulator `publishes` the `location` and `current color` state of all traffic lights in the simulator to the `/vehicle/traffic_lights` topic. This state can be used to generate classified images or subbed into your solution to help you work on another single component of the node. This topic won't be available when running your solution in real life so don't rely on it in the final submission.


## Goal 4: Finalize Waypoint Updater

We should

* Subscribe to `/traffic_waypoint` topic
* Create a callback function `traffic_cb` to react to Red Lights. The function should `alter the speeds` associated with each waypoint leading up to red traffic lights or other obstacles, in order to bring the vehicle to a smooth and full stop. We can use the following helper functions
    * `get_waypoint_velocity(self, waypoint)`: gets the linear velocity (x-direction) for a single waypoint.
    * `set_waypoint_velocity(self, waypoints, waypoint, velocity)`: sets the linear velocity (x-direction) for a single waypoint in a `list of waypoints`. Here, `waypoints` is a list of waypoints, `waypoint` is a waypoint `index` in the list, and `velocity` is the desired velocity.
    * `distance(self, waypoints, wp1, wp2)`: Computes the distance between two waypoints in a list along the piecewise linear arc connecting all waypoints between the two. Here, `waypoints` is a list of waypoints, and `wp1` and `wp2` are the indices of two waypoints in the list. This method may be helpful in determining the velocities for a sequence of waypoints leading up to a red light (the velocities should gradually decrease to zero starting some distance from the light).