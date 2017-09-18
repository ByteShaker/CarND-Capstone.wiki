# Task List

- [x] Waypoint Updater v1
  - [x] Subscribe to /base_waypoints {Miha, Andriy}
  - [x] Find closest waypoint {Miha, Andriy}
  - [x] Find next waypoint {Miha, Andriy}
  - [x] Publish `final_waypoints` {Miha, Andriy}
- [ ] Drive by Wire (dbw) Node
  - [x] Subscribe to /final_waypoints, /vehicle/current_velocity and /vehicle/dbw_enabled {Miha, Andriy}
  - [x] Steering control using PID {Miha, Andriy}
    - [x] Calculate steering angle based on CTE {Miha, Andriy}
    - [x] Publish /vehicle/steering_cmd {Miha, Andriy}
    - [x] Lane keeping test {Miha, Andriy}
  - [ ] Velocity control {Miha, }
    - [ ] Calculate "throttle" and "brake" pedal position based on desired velocity  
    - [ ] Publish /vehicle/throttle_cmd or /vehicle/brake_cmd  
    - [ ] Constant velocity control test  
      - [ ] constant 5m/s  
    - [ ] Velocity step response test  
      - [ ] from 5m/s to 0m/s    
      - [ ] from 0m/s to 5m/s    
  - [ ] Reset controllers when drive-by-wire system is not enabled  
  - [x] Compute CTE {Andriy}
  - [x] Adjust steering using provided `YawController` {Andriy}
  - [x] Publish constant `throttle` to make the car move {Andriy}
  - [ ] Compute `throttle` using PID controller {Miha, Andriy}
- [ ] TL Classifier Node
  - [ ] Data collection   
        - [ ] Manually drive vehicle to follow current lane in simulator and collector log data in rosbag. Let's start with 2 hours data. Topics interested are   
              ** /current_pose  
              ** /vehicle/traffic_lights  
              ** /image_raw  
        - [ ] Find next traffic light and distance to next traffic light given /current_pose  
        - [ ] Extract image and label from rosbag that we recorded. Save image and create csv file with meta data in it. Csv format is:  
              ** image_name,next_traffic_light_index,distance_to_next_traffic_light,traffic_light_state  
  - [ ] Classifier design
  - [ ] Split training and test set
  - [ ] Implement and train TL classifier on training set
  - [ ] Verify TL classifier on test set
  - [x] Implement process_traffic_lights, publish next red 'traffic_waypoint' to waypoint updater (Thomas)
- [ ] Waypoint Updater v2
  - [ ] Subscribe to `traffic_waypoint`
  - [ ] Adjust target linear velocity based on TL
  - [ ] Publish /final_waypoints
  - [ ] Modify DBW node to break and come to a complete stop on red light
- [ ] Integration Test  
  - [ ] Test vehicle driving in simulator  
    - [ ] Verify vehicle can drive in simulator by following traffic light  
      - [ ] Vehicle can drive in a constant velocity 5m/s when traffic light is green  
      - [ ] Vehicle can correctly recognize red traffic light when approaching  
      - [ ] Vehicle can fully stop in front of traffic light  
      - [ ] Verify TL classifier in real world data provided by udacity  

# System Design
_Note: diagram doesn't have TL stuff yet_
![](http://i.imgur.com/vrdqnO4.png)
***
