
### [User Stories](https://github.com/DIT112-V20/group-07/milestone/3?closed=1)
Please press the _'User Stories'_ header to see all issues related to the milestone.

## Requirements 
### Functional Requirements
1. The car should be able to connect to a remote controller.
2. The car should be able to be stopped remotely.
3. The car should be able to drive forward on a remote command.
4. The steering of the car should be controllable by 5 degree increments to each side.
5. The speed of the car should adjustable in five speed settings.
6. The app should allow drivers to manually connect to a Smartcar.
7. The car should stop when the remote connection is lost.

### Non-Functional Requirements 
1. The car control buttons in the app should be easy to understand for 90 percent of drivers.
2. The app should be usable and look similar on different phone sizes.
3. The app should be aesthetically pleasing for 80 percent of app users.
4. The app should have a consistent color scheme to 90 percent of app users.
5. The buttons in the app should have rounded corners.
6. The home screen of the app should show the logo of this project.

## Implementation
### App
- To fulfil the requirements of a remote controller we developed an android app that sends commands to the car via bluetooth.
- The app has a screen for drivers with a vertical slider representing the speed of the car and a horizontal slider representing the steering of the car.
- The vertical slider for the speed is set to only accept 20 percent increments.
- The horizontal slider for the steering is set to only accept 5 percent increments.
- To get the speed and steering commands of the app to the car, the commands are written to the Bluetooth stream.
- Simple drive and stop commands can be sent by pressing the 'START' or 'STOP' buttons.
- To represent a consistent color scheme we used a James Bond color scheme (Grey, Gold, Black and blood red).  

### Car
- The steering and speed commands are read from the Bluetooth Serial.
- The commands are translated and parsed into methods calls, to move and control the car.
- When the car loses connection it stops by a callback method.
- A constant blue light indicates that the car is connected to Bluetooth, a blinking that the connection was lost.

## Value delivered
- Controlling the car based on users input in real-time
- Controlling the car wirelessly
- User-friendly and mobile UI
- Have the user drive the car effortless as a (toy) remote-controlled car 

