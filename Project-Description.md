# Project Description

Project Vulcan aims to create an indoor air quality monitor which uses a mechanical plant avatar to display the data. When the air quality is *Good*, the petals of the mechanical flower will open, and will close when the air quality is considered *poor*. The plant also has several RGB LEDs which can be used to display data in a creative way. The brightness of these LEDs will be dependent on the ambient light in the surrounding area, and the colour of these lights will be dependent on the temperature in the surrounding area.

The whole system will be controlled using a dashboard GUI application on a PC, and the relevant data will be wirelessly communicated to the mechanical flower. All measurements will be made using a Thingy:52 device. The flower will have three modes, an *Environmental Mode* (described above), a *Manual Mode* and an *Extended Mode*. 

When the system is in *Manual Mode*, the user will be able to manually control the petal movements of the flower as well as the colour and brightness of the RGB LEDs. In *Extended Mode*, the flower will open and close depending on how close someone is to the flower as measured using an ultrasonic sensor, and the colour and brightness of the LEDs will depend on the roll and pitch of the Thingy:52 device.

## Block Diagrams

Block diagrams of the various systems in project Vulcan-Blue can be found below:


![thingy52 block diagram 2](https://github.com/harrysteel35/vulcan-blue/assets/107891717/49bde836-ea9c-4591-be60-34ce1a6a9ee8)

<img width="195" alt="nrf block diagram" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/ba4dcdba-316f-464d-9ceb-bb20716931f4">

<img width="181" alt="nucleo block diagram" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/6adcb1ef-6c6d-426c-a99b-326d65d1b343">

