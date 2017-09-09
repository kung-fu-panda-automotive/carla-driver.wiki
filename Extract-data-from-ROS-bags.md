
How to extract data from Udacity provided ROS bags
----------------

I have followed this tutorial:

http://wiki.ros.org/rosbag/Tutorials/Exporting%20image%20and%20video%20data

Put data in `DIR` directory, created the following launch file:

```xml
<launch>
  <node pkg="rosbag" type="play" name="rosbag" args="-d 2 DIR/loop_with_traffic_light.bag"/>
  <node name="image_saver" pkg="image_view" type="extract_images" respawn="false" output="screen">
    <remap from="image" to="/image_raw"/>
  </node>
</launch>
```

And started the process using

```bash
roslaunch export.launch
```

After playing the bag the images were in `~/.ros/frame*.jpg`

Problem: all images are black and white
