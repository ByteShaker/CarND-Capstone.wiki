## Generate bag file
The bag file basically record messages form topics. In our case we want to capture messages from simulator. The simple way is to capture all messages. Here is a command:

    rosbag record -O <bag file name> -a --buffsize=0

The script **genbag** can also used to generate the bag file. Use command 'genbag bag_file_name' to do the same thing.

We actually only need to use message from three topics: /current_pose, /image_color and /vehicle/traffic_lights. To capture only these three topics, use following command:

    rosbag -O <bag file name> /current_pose /base_waypoints /image_color /vehicle/traffic_lights

## Bag file extraction

This bag parser (**scripts/parse_bag.py**) is used to parsing bag file recorded from driving car simulator. Following are steps to use this utility:

    1. Use catkin_make and source devel/setup.bash to setup running environment.
    2. Name the bag file to be 'sim_drive.bag' (or modify the python script to open your file)
    3. Create a folder 'images' for saving all images
    4. Run command 'rosrun bag_parser parse_bag.py'

It will extract all camera images to images/ folder. A CSV file name tldf.csv will be generated. Each row in the CSV file contain:

    image_name,traffic_light_id,distance_to_closest_traffic_light,traffic_light_state

Note: images in bag file should be in **rgb8** format. Modified line 182 in **styx/bridge.py** to use **rgb8** instead of 'passthrough'