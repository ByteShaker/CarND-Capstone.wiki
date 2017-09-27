Meeting 27th Sep   
@andriy and @miha will commit all the features in master and have the vehicle running well with mocked traffic light detector     
@Freidrich @thomas and @lei will run simulator in manual mode and test traffic light detection accuracy in action     
@all will assemble at Saturday meeting and start system integration for 2 hours together      

Meeting: 23rd Sep (traffic light detection)
Short discussion about the designed architecture for the NN. different approaches to be tried.
Udacity might have changed the distance to trafficlight message to sth like distance to stopline, which should be around 25meters different.   
@lei: Generate Images from collected training data (0-50meters distance to traffic light). And Share those over Google Drive. Please also add images with no traffic light at all.   
@lei, thomas, friedrich: Work parallel with almost the same architecture of CNN to test parameters.   
@friedrich: check udacity master for changes and pull if needed.   


Meeting: 18th Sep (traffic light detection)   
@Friedrich will merge updates from udacity/master   
@Friedrich and @thomas will create a mock traffic light detection to unblock @andriy and @miha   
@lei will modify bridge.py to give image and traffic light msg timestamp in the header in lei/bag_parser branch   
@thomas will update distance to traffic light method to use intersection position in config file instead of traffic light position in /vehicle/traffic_lights msg. And push this update to lei/bag_parser branch   
@thomas will add DISTANCE_TO_TRAFFIC_LIGHT_LOWER_BOUND and DISTANCE_TO_TRAFFIC_LIGHT_UPPER_BOUND in parse_bag_lei.py in lei/bag_parser branch. Only the image and label within [DISTANCE_TO_TRAFFIC_LIGHT_LOWER_BOUND, DISTANCE_TO_TRAFFIC_LIGHT_UPPER_BOUND] will be generated into dataset for training and validation   
@lei will create a pull request to merge lei/bag_parser branch with ByteShaker/master
@andriy and @miha will provide DISTANCE_TO_TRAFFIC_LIGHT_UPPER_BOUND closer than which traffic light detection should be functional
@friedrich and @thomas will work on the training pipeline

Meeting: 16th Sep   
@tho will commit the data collection pipe line and data generation pipe line to github   
@tho will write documents/instructions for those pipelines   
@lei will review tho’s pipeline and do data collection in simulator   
@lei will propose a neural net structure and training/validation pipeline   
@andriy will keep working on steering control   

[9:26] 
@andriy will keep working on steering control

Meeting: 13th Sep
- Thomas to create Data recording pipeline for traffic light detection
- Thomas create Data generation pipeline for traffic light detection
- Andriy to finish steering control(fix bug)
- Andriy to syncup with Miha on velocity control

Meeting: 9th Sep
* Task Assignment:
  - Andriy and Miha work on way point follower
  - Andriy works on steering control
  - Mihi works on velocity control
  - Friedrich, Thomas and Lei work on traffic light detection
* Action Iterm:
  - Andriy update improvement on way point follower and path planning
  - Andriy push first working steering controller
  - Lei prepares data set for traffic light detection
  - Lei proposes solution of traffic light detection
  - Lei proposes a CNN architect for traffic light detection

Meeting: 6th Sep  
* Andriy creates a pull request for first working way point follower
* Andriy provides links to the training data got from Udacity Slack channels
* Everyone sets up develop environment
* Picks one task each person  
  ** Waypoint updater v1  
  ** Steering control  
  ** Velocity control  
  ** Traffic light detection   
* Propose following google python style https://google.github.io/styleguide/pyguide.html



1st Meeting: Monday Sept 4th:

Decisions:

* we'll work in groups, individuals assign tasks to themselves, there can be more people in a group 
* we'll fork from https://github.com/ByteShaker/CarND-Capstone - @byteshaker to merge the code
* we'll meet twice per week Wed and Sat (4pm UTC) - @byteshaker to send invitations for next meeting
* we'll define tasks in wiki

Actions:
* until next meeting @all to setup development environment & run the simulator, familiarize with the code
* @rothl to send one liner that gets the car moving
* @all to create backlog of tasks so we can prioritise on the next meeting
* @all to agree on the plan and deadline for the project
