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

The data read from the thingy52 was then transmitted via serial connection to the main PC node as shown below.


<img width="899" alt="screenshot_serial_data" src="https://github.com/harrysteel35/vulcan-blue/assets/141201393/1aa06e00-e27e-49f9-a2d1-bfc2e683c661">



This was sent in JSON format. Using JSON format allows for easy data extraction using Python's JSON library. The data can then be manipulated to be shown on the PC GUI and eventually transmitted through MQTT (the nominated IOT communication with the flower).