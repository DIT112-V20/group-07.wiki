### [User Stories](https://github.com/DIT112-V20/group-07/milestone/5?closed=1)
Please press the _'User Stories'_ header to see all issues related to the milestone.

## Implementation
### App
- To make a map appear in the app we had to use Google Maps API. We created an API key then implemented a new screen in our app that contained a Google Map.
- To show the location of the car on the map, we sent coordinates from the GPS on the car to the App. We then displayed the location by using a green marker on the map.
- To be able to create a path between 2 points we used the Polylines function which is part of the Google Map package. Poylines are created by using the latitude and longitude of two or more points, and then linking those points together.
- To get the path to follow existing roads we used the Google Directions API. We sent a request to Google Directions which returns a string of places that are connected together which in turn creates a path between the two markers on the map.

### GPS
- The NMEA data from the GPS module is parsed into an accessible data format constantly
- The latitude and longitude values are written to the bluetooth stream once every second if the data is valid
- On the app side the values are received, split up and made accessible for the map

## Value delivered
- Visualization of where the car is in the real world
- Planning of driving itinerary 
- Ability to choose destination

## Requeirments 
### Functional Requierments 
- qqq

### Non-Functional Requierments 
- qqq