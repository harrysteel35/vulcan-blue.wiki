# System Diagrams

The mechanical flower will have 3 modes of operation. Environmental, Manual and Extended. The system diagrams for these modes can be seen below, along with a brief description of how the flower operates in each mode.

## Environmental Mode

The open/close of the petals will be dependent on readings from the TVOC readings from the CCS811 sensor onboard the Thingy:52. The brightness of the RGB LEDs will be dependent on the intensity of ambient light as measured by the BH1745NUC sensor onboard the Thingy:52, and colour of these RGB LEDs will change depending on the temperature as measured by the HTS221 sensor onboard the Thingy:52.

<img width="553" alt="System Diagram - Environmental" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/aea8552f-df07-41d0-8fd5-fa0f9c29d9ab">


## Manual Mode

No sensors are required for Manual Mode. The open/close of the petals, as well as the brightness and colour of the RGB LEDs will be controlled by the PC GUI.

<img width="419" alt="System Diagram - Manual" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/697f8c19-8504-4441-91ab-1816d78f0c7c">


## Extended Mode

If both of the Environmental and Manual modes are fully implemented, a third mode will be developed. In this extended mode, the open/close of the flower's petals will vary dependent on the proximity of a person to the flower, as measured by ultrasonic ranging using the HC-SR04 sensor. The colour and brightness of the flower's RGB LEDs will be dependent on the tilt of the Thingy:52 device in the X and Y directions as measured by the onboard accelerometer peripheral (from the LIS2DH12 device)

<img width="554" alt="System Diagram - Extended" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/98306b5a-3abe-48da-a7bc-f935aafa6767">
