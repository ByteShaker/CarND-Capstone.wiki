# Task List

- [ ] Waypoint Updater v1
  - [ ] Subscribe to /base_waypoints {Miha, }
  - [ ] Find closest waypoint {Miha, }
  - [ ] Find next waypoint {Miha, }
  - [ ] Publish `final_waypoints` {Miha, }
- [ ] Drive by Wire (dbw) Node
  - [ ] Subscribe to /final_waypoints, /vehicle/current_velocity and /vehicle/dbw_enabled {Miha, 
  - [ ] Steering control using PID   
    - [ ] Calculate steering angle based on CTE  
    - [ ] Publish /vehicle/steering_cmd  
    - [ ] Lane keeping test  
  - [ ] Velocity control {Miha, }
    - [ ] Calculate "throttle" and "brake" pedal position based on desired velocity  
    - [ ] Publish /vehicle/throttle_cmd or /vehicle/brake_cmd  
    - [ ] Constant velocity control test  
      - [ ] constant 5m/s  
    - [ ] Velocity step response test  
      - [ ] from 5m/s to 0m/s    
      - [ ] from 0m/s to 5m/s    
  - [ ] Reset controllers when drive-by-wire system is not enabled  
  - [ ] Compute CTE
  - [ ] Compute steering using provided `PID` controller
  - [ ] Adjust steering using provided `YawController`
  - [ ] Publish `steer`
  - [ ] Publish constant `throttle` to make the car move {Miha, }
  - [ ] Compute `throttle` using PID controller {Miha, }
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
  - [ ] Publish next red TL waypoint to `traffic_waypoint`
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
