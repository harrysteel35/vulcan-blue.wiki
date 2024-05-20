# Bluetooth Communication Protocol

As mentioned on the [Wireless Network Communications](https://github.com/harrysteel35/vulcan-blue/wiki/Wireless-Network-Communications) page, the data form the Thingy:52 will be encoded into the *URL* of an Eddystone packet broadcast.

![eddystone](https://github.com/harrysteel35/vulcan-blue/assets/107891717/5f1f1a87-ad4b-470d-ad21-57588d1519db)

It is important to note that the Thingy52 can update its BLE transmission once every 100ms. This can limit the frequency of updating the data measurements on the GUI. The advantage of using Eddystone packets to transmit our data is that 17 Bytes of data can be sent in each transmission. As a comparison, the iBeacon protocol can only send 4 bytes of data per transmission.

## *URL* Data Format for this Project
The first 3 bytes of the URL will be used as preamble (or verification) bytes. They will be 0x45, 0x83, 0x17. This is because "458317" are the first 6 digits of the student number of one of our team members. This is to ensure that the only Eddystone packets received are those sent by a Thingy52 in our sensor network.

Following these 3 bytes, there are 14 byes of data that are sent. Seven sensor measurements are encoded into 16-bits (2 bytes) each. These are Accelerometer X, Y and Z measurements from the LIS2DH12, the Temperature measurement from the LPS22HB, the Humidity measurement from the HTS221, and the CO2 and TVOC measurements from the CCS811.



## BLE Message Protocol Diagram

A message protocol diagram for the BLE communicaiton can be found in the figure below:


<img width="583" alt="BLE Message Protocol Diagram 2" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/b31e974a-b51b-4bbc-8c53-9919c424c16e">
