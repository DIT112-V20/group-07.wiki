

### [User Stories](https://github.com/DIT112-V20/group-07/milestone/4?closed=1)
Please press the _'User Stories'_ header to see all issues related to the milestone.

## Requirements 
### Functional Requirements 
1. The car should detect obstacles in front of the car. 
2. The car should detect obstacles to the left of the car. 
3. The car should detect obstacles to the right of the car.
4. The car should stop when it detects an obstacle that is closer than 15 cm in front of the car. 
5. The car should not react to input from the user while avoiding an obstacle. 
6. The should drive around the obstacle and stop in line with the direction it was driving.
7. The car should evaluate if there is objects on either side of the car when it has stopped because of an object in front of the car. 
8. The car should turn 180° if there are objects of either side of the car when it has stopped because of an object in front of the car. 
9. The car should turn to the left if there is no object on the left side of the car when it has stopped because of an object in front of the car. 
10. The car should turn to the right if there is no object on the right side of the car when it has stopped because of an object in front of the car.  

### Non-Functional Requirements 
1. The car should detect obstacles in front of the car 99% of the time.
2. The car should detect obstacles to the left of the car 90% of the time.
3. The car should detect obstacles to the right of the car 90% of the time.
4. The car should drive around the object smoothly.

## Implementation
### Car
- The car will constantly evaluate if there is an object in front of the car. 
- If there is an object closer than 15 cm to the front-sensor, the car will stop and not translate input from the user.  
- The car will then evaluate if there are obstacles on either side of the car and turn to the side that is empty.
- If both sides are empty it will turn to the right, and if none are it will turn around 180° and stop.
- The car will then drive effortlessly around the object, evaluating every 40 cm if there is an object and line up at the same place it stopped in front of the car.
- Finally, the car will start translating input from the user and thereby move accordingly.

## Value Delivered
- Preventing the car from driving into obstacles 
- Assisting the driver to not destroy the car 