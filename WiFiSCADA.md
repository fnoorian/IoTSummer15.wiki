# A WiFi SCADA (Supervisory Control And Data Acquisition) system using esp8266

The goal is to control multiple Arduino boards, through TWI, using a NodeMCU board.

Steps:

1. Study TWI (I2C)
  * TWI tutorial: http://www.embedds.com/programming-avr-i2c-interface/
  * Arduino library: https://www.arduino.cc/en/Reference/Wire
2. Define a messaging structure between NodeMCU (master) and Arduino (slave)
3. Create a slave node using Arduino
4. Create a master node with NodeMCU
  * Resources: https://github.com/nodemcu/nodemcu-firmware/wiki/nodemcu_api_en
5. Create a webserver (a [JSON-RPC](https://en.wikipedia.org/wiki/JSON-RPC) or a [Webservice](https://en.wikipedia.org/wiki/Web_service)) to control NodeMCU via WiFi
6. Control NodeMCU webserver using javascript or Python