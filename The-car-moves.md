Short Descriptive text explaining goals and motivation behind this milestone

## User Stories
- As a driver I want it so that when the car is moving forwards its moving straight, not tending to the right or left, so 
  that I can go straight.
- As a driver, I want the car to be able to configure the car to drive a certain distance, so that I can order the car to 
  move to a precise location.
- As a driver, I want the car to be able to move forward, so that I can move.
- As a driver, I want the car to be able to move backwards, so that I don't have to do a 180 degrees turn every time I 
  want to move in the opposite direction.
- As a driver, I want the car to be able to brake so that I can avoid crashing into walls.
- As a driver, I want the car to be able to turn left so that I can move to the left.
- As a driver, I want the car to be able to turn right so that I can move to the right.


## Implementation
- By testing we have come up with an offset angle to make the car go more straight. The car tend to go more to the right 
  when driving forward than backwords. The offset angles are therfore hardcoded to be -11.5 for moving forward and -6.7 
  when moving backwards.  
- By hardcoding a distance in centimeters and use already existing methods for the libraries we were able to make the car 
 drive the distance we wanted. 
- By using the method car.setSpeed(); we were able to make the car move backwords, forwards and stopping by using either a 
 negative or possitive speed between -100 to +100 including 0 for stopping.
- To make the car turn left and right we used the methods car.setSpeed(); and car.setAngle(); the speed works the same way as for driwing forward/backword. The angle are set to negative degres fro turing left and positive degres for turing right.

## User Scenarios