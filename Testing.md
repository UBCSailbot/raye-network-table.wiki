# Manual Systems Testing
## Rudder
### BBB
The BBB is connected to the CANbus. As of right now, _mock_ data is constantly being outputted onto the CANbus.
1. Start network_table_server

2. Run bbb_canbus_listener

This will read data from the CANbus and write it to the network table

3. Run bbb_eth_listener

This script will send data from the network table to the NUC via an ethernet connection/socket

### NUC
1. Start the roscore

2. Run nuc_eth_listener

This script will retrieve data sent from the BBB and publish it to the /sensors rosnode

3. Run AIS

4. Run local_pathfinding

5. Run boat_controller

## Rockblock+
### Land Server
1. Run land_satellite_listener

### BBB
1. Start network_table_server

2. Run bbb_satellite_listener

## AIS

## LTE
