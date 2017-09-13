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