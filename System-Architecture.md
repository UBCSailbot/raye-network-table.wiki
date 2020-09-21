Raye is an autonomous sailboat designed to sail from Vancouver to Hawaii.
Here is a diagram of all the existing software for the boat, and how it's connected:

![](https://github.com/UBCSailbot/network-table/blob/master/images/system_architecture.png)

* The Intel NUC is a relatively powerful computer which runs pathfinding and simulation code. Communication between software here is done via [ROS](https://en.wikipedia.org/wiki/Robot_Operating_System). It is located on the boat.  
  Software which runs in the Intel NUC:
* * Local Pathfinding generates local level waypoints given sensor data and AIS data (data about other boats in the area)
* * Simulator takes in waypoints from local pathfinding, as well as sensor data, and generates motor outputs to control the boat
* * nuc-eth-listener handles communication with the BBB
* The BBB ([BeagleBone Black](https://beagleboard.org/black)) is a relatively weaker computer similar to a raspberry pi. It is connected directly to many other components
  on the boat, It does not do any complex calculations itself, and is more responsible for routing and gathering information.  It is located on the boat. 
  Software which runs on the BBB
* * network-table acts as a database and central communication hub for all the data relevant to controlling the boat. Sensor data, AIS data, waypoints from global pathfinding are all stored inside the network table.
* * bbb-eth-listener handles communication with the nuc
* * bbb-canbus-listener handles communication with the CANbus sensor network
* * bbb-ais-listener handles communication with AIS
* * bbb-rockblock-listener handles communication with the rockblock satellite modem, and hence with the satellite connection
* [CANbus Network](https://en.wikipedia.org/wiki/CAN_bus) connects all the sensors and motors to the BBB. It is located on the boat. 
* On Shore Server is responsible for displaying diagnostic/sensor data from the boat on a webpage, as well as running global pathfinding code and sending the generated waypoints to the boat via satellite connection. The on shore server can be located anywhere, but is not physically part of the boat.
