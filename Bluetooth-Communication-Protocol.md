# Bluetooth Communication Protocol

As mentioned on the [Wireless Network Communications](https://github.com/harrysteel35/vulcan-blue/wiki/Wireless-Network-Communications) page, the data form the Thingy:52 will be encoded into the *Major* and *Minor* parameters of the iBeacon broadcast.

<img width="356" alt="iBeacon" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/4677bc6a-c540-4b58-a382-1401c7a0065c">


## *Major* Parameter
The *Major* parameter will be used to communicate what type of data is being transmitted. This is 16 bits of data, which is the size of two char variables. As such, the *Major* parameter will be encoded as being two characters correcponding to the measurement that is being transmitted. For example:

* TT - Temperature measurement
* HH - Humidity measurement
* CC - CO2 measurement
* VV - TVOC measurement
* LL - Light intensity measurement
* XX - Accelerometer X tilt measurement
* YY - Accelerometer Y tilt measurment

## *Minor* Parameter

The *Minor* parameter is also 16 bits and will be used to transmit the data itself.

## BLE Message Protocol Diagram

A message protocol diagram for the BLE communicaiton can be found in the figure below:


<img width="583" alt="BLE Message Protocol Diagram 2" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/b31e974a-b51b-4bbc-8c53-9919c424c16e">
