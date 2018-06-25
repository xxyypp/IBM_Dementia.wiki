# Introduction
The device needs to be able to detect when the user needs help without requiring an active participation. Sensors are therefore needed, and by using the sensor data, Paige tries to determine how the user is feeling. Patient temperature, humidity (related to sweat) and heart rate were determined to be the most basic and easy to use health signals. Paige is therefore equipped with an Adafruit BME280 Temperature and humidity sensor and a Pulse sensor.

***

## Design choices:
These sensors are soldered onto a board, fixed under the Raspberry Pi’s that is directly connected to the computer’s GPIO pins. Their positioning allows them to be as close as possible to the patient’s skin.

For optimal operating conditions, the BME280 needs to face the skin, yet the board connecting the GPIO pins to the soldering board faces up. The decision to split the board in two and reverse one half was therefore taken. The pulse sensor and its Analog to Digital converter are both on the same board as the GPIO connection whereas the temperature sensor is on the reversed board.

To save space on the soldering board, only one column of the GPIO connector was soldered onto the the board since all the pins used by the Prototype lie on the odd numbered pin side. 

## Assembling the board:
The board has four major components, the row connection to the GPIO pins (Pin 1-39, only odds), the ADS1115 Analog to Digital converter (ADC), the pulse sensor connections and the BME280 temperature and Humidity sensor.

![Sensor image 1](https://raw.githubusercontent.com/xxyypp/IBM_Dementia/master/Documentation/doc_res/Sensor1.png)

As illustrated in the schematic, the ADC directly connects to the GPIO row with the following connections:
* VDD to Pin 1
* Ground to Pin 9
* SCL to Pin 5
* SDA to Pin 3

![Sensor image 2](https://raw.githubusercontent.com/xxyypp/IBM_Dementia/master/Documentation/doc_res/Sensor2.png)

The pulse sensor connects to both the GPIO row and the ADC:
* Vcc to Pin 17
* Ground to Pin 25
* Signal to A0 of the ADC

The BME280 communicates to the GPIO pins through the ADC:
* Vin to VDD of the ADC
* Ground to Ground of the ADC
* SCK to SCL of the ADC
* SDI to SDA of the ADC

![Sensor image 3](https://raw.githubusercontent.com/xxyypp/IBM_Dementia/master/Documentation/doc_res/Sensor3.png)

Once everything is connected properly, both sides can be fixed to the bottom of the Raspberry Pi, with the BME280 reversed as such:

![Sensor image 4](https://raw.githubusercontent.com/xxyypp/IBM_Dementia/master/Documentation/doc_res/Sensor4.png)

## Using both the display and the GPIO Pins:
The sensor board doesn’t directly connect to the Raspberry Pi’s GPIO Pins since these are all used to connect the PiTFT screen. The ribbon cable that goes to the sensor board comes from the bottom of the PiTFT on a relayed GPIO connection.




