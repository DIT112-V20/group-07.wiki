

### [User Stories](https://github.com/DIT112-V20/group-07/milestone/6?closed=1)
Please press the _'User Stories'_ header to see all issues related to the milestone.

## Requirements 
### Functional Requirements 
- The end-user should have access to an interface that allows him to set a delivery location.
- The driver should have access to an interface that allows him to drive the car.
- The application should contain interfaces for both the end-user and the driver.
- The user should be able to choose whether he's a driver or an end-user.


### Non-Functional Requirements 
- The user should be able to choose to set a delivery location by typing his address.

## Implementation
### App
- We created a selection screen from which you select if you are a user or a driver. If you select driver, you end up in the drivers screen which has controllers for the car and a map button which would send you to the map and you can see where to go. If you select the user, you end up in the map where you can set you delivery address and also follow the car as it approaches your destination.
- To be able to set a delivery address on the map, we used the Google Places API and created an AutoComplete Searchbar, which is part of the Google Map package. We had to add the Google Places API to our API key and then the search bar from Google does the rest.
## Value delivered
- The user has a specific interface that matches their needs.
- The search bar offers a precise way to set you delivery address.
- The driver has a specific interface that matches their need, controller and delivery address.

## Requirements 
### Functional Requirements 
- The end-user should have access to an interface that allows him to set a delivery location.
- The driver should have access to an interface that allows him to drive the car.
- The application should contain interfaces for both the end-user and the driver.
- The user should be able to choose whether he's a driver or an end-user.


### Non-Functional Requirements 
- The user should be able to choose to set a delivery location by typing his adress.