# Key Performance Indicators

## 1. Data Updata Frequency

All measurements should be updated at a rate of 1Hz or faster.

## 2. Accuracy of Measurements

All sensors must be calibrated to give accurate measurements. For example:
* Temperature measurement (in degrees Celsius) must be calculated to 1 decimal point
* Humidity (%) must be calculated to 1 decimal place

## 3. Response Time of Mechanical Flower

The open/close of flower petals and colour/brightness of the RGB LEDs on the mechanical flower must respond to environmental changes or user input (depending on the operation mode) within 3 seconds.

## 4. GUI Responsiveness

The GUI must be responsive to user input and have a discernable impact on the operation of the mechanical flower. It should be able to change the mode of the flower, and when the system is in flower mode, all components of the flower should be configurable from the GUI.

## 5. GUI Refresh Rate

The display on the GUI should refresh at a rate of 1Hz or faster.

## (DRAFT) 6. Robust Response to Communication Loss

In the event of lost comminication between the Thingy:52 and the PC GUI, the flower should automatically be switched to its manual operation mode.