# System Diagram

The mechanical flower will have 2 modes of operation. **Environmental** and **Motion**. A system diagrams for the overall system can be seen below, along with a brief description of how the flower operates in each mode.

<img width="591" alt="system" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/af9d335d-518d-4af7-bb73-49a3871f4898">


## Environmental Mode

The open/close of the petals will be dependent on readings from the TVOC and C02 readings from the CCS811 sensor, as well as the Humidity reading from the HTS221 sensor and the Temperature reading from the LPS22HB sensor. Al of these sensors are onboard the Thingy52. This open/close will be conrolled by a data-fusion algorithm which takes all of these sensor values into account. 

The brightness of the RGB LEDs will be dependent on the humidity measurement alone as measured by the HTS221 sensor onboard the Thingy52, and colour of these RGB LEDs will change depending on the CO2 levels as measured by the CCS811 sensor onboard the Thingy52.


## Motion Mode

In this mode, the open/close of the flower's petals will vary dependent on the accelerometer reading on the Z axis, as measured by the LIS2DH12 sensor. The colour and brightness of the flower's RGB LEDs will be dependent on the tilt of the Thingy52 device in the X and Y directions as measured by the onboard accelerometer as well.

