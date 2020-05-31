
### [User Stories](https://github.com/DIT112-V20/group-07/milestone/2?closed=1)
Please press the _'User Stories'_ header to see all issues related to the milestone.

## Requirements 
### Functional Requirements 
1. The car should be able to move forward.
2. The car should be able to move backward.
3. The car should be able to stop when moving.
4.  The car should be able to turn to the left when moving forward & backward.
5. The car should be able to turn to the right when moving forward & backward.
6. The car should drive straight when moving forward.
7.  The car should drive straight when moving backward. 
8. The car should be able to drive a specified distance. 

### Non-Functional Requirements 
1. The car should not deviate more than 5° from a straight line when driving forward. 
2. The car should not deviate more than 5° from a straight line when driving backward. 
3. The car should not deviate more than 3 cm from the specified distance when driving a specified distance.

## Implementation
### Car 
- By testing, we have come up with an offset angle to make the car go more straight. The car tends to go more to the right when driving forward than backward. The offset angles are therefore hardcoded to be -11.5 for moving forward and -6.7 
  when moving backward.  
- By hardcoding a distance in centimeters and use already existing methods for the libraries we were able to make the car drive the distance we wanted. 
- By using the method car.setSpeed(); we were able to make the car move backward, forwards, and stopping by using either a 
 negative or positive speed between -100 to +100 including 0 for stopping.
- To make the car turn left and right we used the methods car.setSpeed(); and car.setAngle(); the speed works the same way as for driving forward/backward. The angle is set to negative degrees for turning left and positive degrees for turning right.

## Value Delivered
- The car drives straight
- Developers can test their code on the platform and see what effect it has on the car 
