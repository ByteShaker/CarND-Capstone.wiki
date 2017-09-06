# Task List

- [ ] Waypoint Updater v1
  - [ ] Subscribe to /base_waypoints
  - [ ] Find closest waypoint
  - [ ] Find next waypoint
  - [ ] Publish `final_waypoints`
- [ ] Drive by Wire (dbw) Node
  - [ ] Subscribe to /final_waypoints, /vehicle/current_velocity and /vehicle/dbw_enabled
  - [ ] Steering control using PID   
        - [ ] Calculate steering angle based on CTE  
        - [ ] Publish /vehicle/steering_cmd  
        - [ ] Lane keeping test  
  - [ ] Velocity control  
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
  - [ ] Publish constant `throttle` to make the car move
  - [ ] Compute `throttle` using PID controller
- [ ] TL Classifier Node
  - [ ] Data collection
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
