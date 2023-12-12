Welcome to the SwiftShuttle WiKi!


## Introduction
The app's concept is that workers are dropped off and boarded at Manyata Tech Park by a shuttle that circles the tech park. It is difficult to track and difficult to determine the shuttle's whereabouts. The application is intended to assist Manyata employees in locating the bus and determining its distance from the tech park's specified bus stops. With this app, employees will find it simple to leave the workplace whenever they want to. Instead of waiting around at the bus stop for a long time for the shuttle to arrive, they can check the shuttle's location and get going.

## Architecture Diagram
![Architecture Diagram](https://github.ibm.com/CIO-Ideathon-Q4-2023/Shuttle-service-app-Techjutsu/blob/main/Assets/Architecture%20Diagram.jpg)
- In our architecture diagram, we have 2 react native apps and 1 python fast api backend to calculate the distance.
- User (react native)
  - It displays the map of Manayata tech park.
  - It has markers for the bus stops and to display the current location.
  - You have a drop down to select the bus stop and our server fetches us the details of the distance and time from the selected bus stop (not current location).
  - The server takes the selected bus stop and gets the latest location of the bus from redis and does the calculation.
  - Please check the below snapshots of the `User`
- Driver (react native)
  - It displays the button of switching on location sharing.
  - It can be turned off. 
  - The driver app sends the co-ordinates for every 10 seconds to server.
  - Please check the below snapshots of the `Driver`
- Server (python fast api)
  - The python has 2 APIs
  - Post Location
    - When the co-ordinates are received from the driver app, the details are kept in redis database.
  - Get Estimation API
    - When the user selects the bus stop from the dropdown, this API gets invoked, and takes the latest co-ordinates from redis and calculates the distance, time and returns it for particular bus stop.
- For running the code check README.md

## Flow
- Driver has to switch on the location sharing in the "ShuttleDriver" app. 
  - For every 10s, the location will be shared to the server.
  - Location details are stored in the redis. 
  - The driver who is driving has to keep the sharing on. Once he steps down, he can turn off the location.
- Server
  - Server receives the location details from the driver app and stores it in redis.
  - It has the capabilities to calculate the distance and time it takes based on the path.
- User
  - In user app, we have map which displays the current location of the user and all stops.
  - A drop down is provided, upon selection of the bus stop, we get the distance and time it takes. 
 
## Scope for Improvements
- Tagging the driver devices to bus. 
  - If we do that, we can improve our display of distance and time specific to the bus. Currently it is the current running bus. 
- Possibility of live tracking 
- We can improve the design changes in the User and driver app.

## Sample Screenshots
#### Driver
![Driver Live Location sharing](https://github.ibm.com/CIO-Ideathon-Q4-2023/Shuttle-service-app-Techjutsu/blob/main/Assets/Dlive.png)
#### User
![User](https://github.ibm.com/CIO-Ideathon-Q4-2023/Shuttle-service-app-Techjutsu/blob/main/Assets/User.png)