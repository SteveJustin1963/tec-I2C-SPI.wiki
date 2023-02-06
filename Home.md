
## I2C 
The Inter-Integrated Circuit (I2C) is a communication protocol that enables the transfer of data between multiple integrated circuits (ICs). It uses a two-wire system, consisting of a serial data line (SDA) and a serial clock line (SCL), to transmit information between ICs on a single circuit board or between multiple circuit boards.

Data is sent in packets, which consist of address and data information, and are synchronized using the clock line. The communication between ICs follows a master-slave protocol, where the master IC initiates all communication and the slave IC responds to its requests.

I2C is well-suited for connecting a large number of devices, as it allows multiple devices to be connected to the same bus and has a lower data transfer rate compared to other protocols. This makes it an ideal choice for small data transfers between multiple devices.


## SPI 
The Serial Peripheral Interface (SPI) is a communication protocol designed for high-speed data transfer. Unlike the Inter-Integrated Circuit (I2C) protocol, which uses a two-wire system, SPI uses a full-duplex communication system that allows for faster data transfer rates.

SPI is ideal for applications where high data transfer rates are necessary and only a small number of devices need to be connected. This is because the full-duplex communication system allows for simultaneous transmission and reception of data, resulting in faster data transfer rates.

In an SPI system, there is a single master device that controls the communication and one or multiple slave devices that respond to the master's requests. The master device generates the clock signals that synchronize the data transfer, and the slave devices send and receive data based on these clock signals.

Overall, SPI is best suited for situations where high-speed data transfer is required, and a limited number of devices need to be connected.

 
 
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

