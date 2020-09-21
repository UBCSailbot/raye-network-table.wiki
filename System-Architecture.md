Raye is an autonomous sailboat designed to sail from Vancouver to Hawaii.
Here is a diagram of all the existing software for the boat, and how it's connected:

![](https://github.com/UBCSailbot/network-table/blob/master/images/system_architecture.png)

* The Intel NUC is a relatively powerful computer which runs pathfinding and simulation code.  It is located on the boat. 
* The BBB (BeagleBone Black) is a relatively weaker computer similar to a raspberry pi. It is connected directly to many other components
  on the boat, It does not do any complex calculations itself, and is more responsible for routing and gathering information.  It is located on the boat. 
* [CANbus Network](https://en.wikipedia.org/wiki/CAN_bus) connects all the sensors and motors to the BBB. It is located on the boat. 
* On Shore Server is responsible for displaying diagnostic/sensor data from the boat on a webpage, as well as running global pathfinding code and sending the generated waypoints to the boat via satellite/LTE connection. The on shore server can be located anywhere, but is not physically part of the boat.
