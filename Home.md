
I2C (Inter-Integrated Circuit) is a type of serial bus protocol used to connect multiple integrated circuits (ICs) together. It is used to transfer data between ICs on a single circuit board, or between multiple circuit boards. I2C is a two-wire system that consists of a serial data line (SDA) and a serial clock line (SCL). The data line is used to send data between the two ICs, while the clock line is used to synchronize the data. Data is transferred between the ICs in packets, which are sets of bits that contain both address and data information. The two ICs communicate with each other using a master-slave protocol, in which the master IC initiates all communication and the slave IC responds to the requests from the master.


As a general rule of thumb, SPI is better suited for situations where high data transfer rates are required and a small number of devices need to be connected. This is because SPI uses a full-duplex communication system and allows for faster data transfer rates than I2C. On the other hand, I2C is better suited for situations where a large number of devices need to be connected and the data transfer rate can be slower. This is because I2C uses a multi-master bus and allows for more devices to be connected to the same bus, making it more suitable for small data transfer between multiple devices.
 
 
 
- model from the ref examples to port i2c to the tec-1
- https://easyeda.com/editor#id=4ec3298aecf449f3be1aadabb0c80a82
- https://github.com/SteveJustin1963/tec-Tiny-RTC
- 

### i2c toys, devices, etc
- Accelerometers
- Actuators
- ADCs
- Amplifiers
- Analog-to-digital converters
- Audio codecs
- Automotive sensors
- Biometric sensors
- Bluetooth modules
- Cameras
- CAN controllers
- Climate sensors
- CO2 sensors
- Current sensors
- DACs
- Digital-to-analog converters
- Displays
- DVD players
- EEPROM memory
- Environmental sensors
- Ethernet controllers
- Firewire controllers
- Gaming controllers
- GPS modules
- Gyroscopes
- Headphones
- I/O expanders
- Industrial sensors
- Infrared sensors
- Joysticks
- Keyboards
- LCD displays
- LED drivers
- Light sensors
- Magnetometers
- Memory chips
- Mice
- Microphones
- Monitors
- Motor drivers
- OLED displays
- Optical sensors
- Optocouplers
- Pressure sensors
- Printers
- Real-time clocks
- Relay drivers
- Scanners
- SD card interfaces
- SD cards
- SDIO controllers
- servo  
  - https://www.auselectronicsdirect.com.au/16-channel-12-bit-pwm-servo-motor-driver-module-pc?gclid=Cj0KCQjw54iXBhCXARIsADWpsG_12rQjCZjtpo01LxsLLkQ_KE3-Nj6plgwsNtYB68HU6dnAP4un6FwaAvUJEALw_wcB
  - https://core-electronics.com.au/adafruit-16-channel-12-bit-pwm-servo-driver-i2c-interface-pca9685.html
- Security chips
- Security sensors
- Serial EEPROMs
- Soil moisture sensors
- Solenoid drivers
- Speakers
- Temperature sensors
- Touchscreens
- TVs
- USB chips
- USB controllers
- Video codecs
- Voltage regulators
- Webcams
- Wi-Fi modules
- Wireless transceivers

## References
 
- https://k1.spdns.de/Develop/Hardware/K1-Bus%20Z80%20CPU%20board%20with%20SRAM/
- https://github.com/Kris-Sekula/CA80/blob/master/RTC/RTC_0x2000_0x2300_v1.4.asm
- https://mygeekyhobby.com/2020/04/06/i2c-bit-banging-on-z80-with-8255a/
- https://github.com/1971Merlin/SPI2C
- https://github.com/VladimirBakum/Z80/blob/master/I2C.asm  see my comments in the code
- 
- 

