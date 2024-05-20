# Progress

## 26/04/2024 - PC GUI Application Created

The structure of a PC GUI has been developed using Python tkinter. This GUI can switch between the three modes, and has functional sliders.


The figure below shows the interface for the *Environmental Mode* 

![GUI Environmental](https://github.com/harrysteel35/vulcan-blue/assets/107891717/a5a62281-33ad-43c4-8257-84e8fc240794)


The figure below shows the interface for the *Manual Mode* 

![GUI Manual](https://github.com/harrysteel35/vulcan-blue/assets/107891717/e5491072-66d1-4e66-ae5a-df18621b8fe5)


The figure below shows the interface for the *Extended (Motion) Mode* 

![GUI Extended](https://github.com/harrysteel35/vulcan-blue/assets/107891717/100d44bb-a4f2-491b-b74d-02c8a0c5d48a)




## 28/04/2024 - Thingy52 Functionality for Milestone Assessment

The figures below showcase the progress made thus far on the firmware to be used on the Thingy52 device. Temperature, Humidity and Accelerometer measurements can be made.

Below is a snippet of the main function.

<img width="442" alt="Progress Thingy52 Main function" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/e1647ea5-c67e-4d1b-abf4-d1db5b7918aa">

The figure below is a snipped of the printed outputs from the thingy52

<img width="387" alt="Progress Thingy52 Output" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/691217c5-7f2c-4020-b874-87f2821b3f4e">

## 06/05/2024 - PC GUI Redesign

The figures below show a redesigning of the GUI. This was primarily due to a functioning issue with the previous method being difficult to have labels updating to show each bit of incoming serial data from the thingy52 sensors. Previously intended Manual Mode was scrapped due to the implementation of the Motion Mode. As manual mode was intended to be there for testing and debugging, it was found that the motion mode could do the same which in-turn led to redundancy.

Below is the new design for the GUI


<img width="303" alt="screenshot_homepage" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/7f00bff3-1254-447d-a96e-89c857346d10">


Homepage - Showcases all the received data from the thingy52




<img width="301" alt="screenshot_environmental_mode" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/d4171a9d-46f1-496e-bc97-a6a26bfe9a75">


Environmental Mode - Showcases all the data necessary for the function of the app - Air Quality Monitoring






<img width="298" alt="screenshot_motion_mode" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/e82feaa8-b233-47d6-9de2-13695ae50b03">


Motion Mode - Showcases the data related to the motion of the thingy52. i.e. AccelerationX, AccelerationY, AccelerationZ.






<img width="305" alt="screenshot_distance_mode" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/f7cb234c-644e-47eb-8d29-a5ec9e381662">


Distance Mode - Used for localisation of the thingy52 in relation to the plant (i.e. centre dot).



## 14/05/2024 - Implemented reading data from sensors using the thingy52 and nRF52840.

The data read from the thingy52 was then transmitted via serial connection to the main PC node as shown below. The application would be using the following sensor readings from the thingy52: RSSI, TVOC, CO2, Humidity, Temperature, Accelerometer data (X, Y, Z).


<img width="899" alt="screenshot_serial_data" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/1aa06e00-e27e-49f9-a2d1-bfc2e683c661">



This was sent in JSON format. Using JSON format allows for easy data extraction using Python's JSON library. The data can then be manipulated to be shown on the PC GUI and eventually transmitted through MQTT (the nominated IOT communication with the flower).


## 15/05/2024 - Implemented serial GUI (dashboard) interface.

The GUI now uses the pySerial library to read the incoming data from nRF52840. This data is decoded and the key data fields are extracted using python's JSON library. From this, we are able to have the GUI showcasing the data as it comes in with a refresh rate of 100ms (10 Hz). This is then allows for further implementation of additional features using this data.





<img width="531" alt="screenshot_pyserial_code" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/3bf1f914-064c-461d-8ea5-dc9856ca9a4f">


## 15/05/2024 - Implemented MQTT communication interface.

MQTT was implemented to send the data in JSON format to our MQTT topic (un45235205) at our UQ broker: csse4011-iot.zones.eait.uq.edu.au


<img width="717" alt="screenshot_mqtt_send_1" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/0615fd6f-a13f-4b73-902b-8f6d448da0b1">



<img width="719" alt="screenshot_mqtt_send_2" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/f90bb17a-99e9-4669-a403-038077369d8d">


The team implemented the MQTT connecting to the CSSE4011 broker: "csse4011-iot.zones.eait.uq.edu.au". This would be the broker that the plant controller will be connected to.


<img width="755" alt="screenshot_mqtt_explorer" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/85eb0c41-8264-43d7-ac87-4eee4ed55db3">


## 17/05/2024 - Updated the GUI interface to update the Sensor Distance Mode.

Sensor distance mode collects the RSSI data and then translates this to metres using a particular path loss model.


<img width="302" alt="screenshot_distance_mode_2" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/c896d846-ad8c-4d66-a39b-d3ecf5d86992">

Below is the path-loss-model utilised. This still gives fairly inaccurate distance readings and thus a Kalman Filter implementation will be utilised to reduce the inaccuracy which may occur due to noisy measurements.

<img width="265" alt="screenshot_path_loss_model" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/29c703a3-3141-434b-9105-0895aedb4c59">







