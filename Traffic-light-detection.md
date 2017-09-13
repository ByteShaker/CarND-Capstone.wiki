Here’s two bag files with an image feed from the Udacity self-driving car’s camera in the test lot and a topic containing the car’s position: 
https://drive.google.com/file/d/0B2_h37bMVw3iYkdJTlRSUlJIamM/view?usp=sharing

**Proposal by Lei**  
  **Work flow:**  
    1. Locate next traffic light with localization and map data   
    2. Start traffic light classification when vehicle is close to next traffic light (distance_to_classifier_traffic_light_threshold)   
    3. Traffic light classifier takes entire image as input and output the state of the traffic light   
    4. Stop traffic light classification when vehicle passed that traffic light   
  **Note:**   
    i) Choose distance_to_classifier_traffic_light_threshold such that vehicle will be able to stop in time and image got from simulator has enough pixels for traffic lights in that distance 

**Data recording pipeline:**    
Python script that records /image_color, /base_waypoints, /current_pose, /traffic_waypoint and /vehicle/traffic_lights topics into rosbag once simulator is running    
**output:** rosbag with all the topics    

**Data generation pipeline**    
Python script that takes data recorded in "Data recording pipeline" as input, parse and synchronize all the messages to extract images and ground truth labels    
**Workflow:**
1. Load rosbag recorded with Data recording pipeline    
2. Parse all topics and synchronize messages to create TrafficLightDetectionFrame. TrafficLightDetectionFrame     contains timestamp, base_waypoints, current_pose, traffic_waypoint, image and traffic_lights_state    
3. Calculate next traffic light index using current_pose, base_waypoints and traffic_waypoints    
4. Calculate distance to next traffic light in every TrafficLightDetectionFrame    
5. For each TrafficLightDetectionFrame, save image in folder, save image name, distance_to_next_traffic_light and next_traffic_light_state into csv file to create dataset for training and validation    