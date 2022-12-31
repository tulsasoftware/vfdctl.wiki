# Resetting the Controller
`WARNING: Do NOT change the switch from 'base' to 'pwr'. This does not toggle power and it has the side effect of putting 24VDC onto the 5VDC MKR485 board. The board can tolerate a surge, but leaving it in the wrong position for too long may cause damage to the MKR485 board.`
- An application reset can be performed by single clicking the 'reset' button on the controller
- An application / hardware reset can be performed by removing 24V power AND any micro USB power connected to the controller

# MQTT Client Connectivity
In order to provide more resilient connectivity, the application is very optimistic about its connectivity to the broker. Error codes for disconnections may be latent from when they actually failed due to long timeouts. Therefore, the activity for 'publish' may flash multiple times before the disconnection is captured in the status LED.

# LED Status Patterns
The status LED gives insight into how the controller is behaving without being connected to it.

In a proper operating state, the status LED will be off while flashing in bursts upon activity. The number of bursts can help identify what activity is being performed.

In an errored state, the status LED will be solid and periodically flash a number of times to indicate what error is present.

During controller setup / initialization (ran at first boot or on error recovery) there are patterns specific to the setup process.

## Good LED Patterns

(1x)* - Message received

(2x)** - Published Telemetry

(3x)*** - Processed a command to write a Modbus register

## Error LED Patterns

(3x)*** - Failed Modbus register write
* Ensure the Modbus server ID listed in the configuration is online
* Check comm wiring between the Modbus client and server
* Check configuration of the Modbus command server number

(4x)*** - Lost connection to MQTT broker
* Ensure the Modbus server ID listed in the configuration is online
* Check comm wiring between the Modbus client and server
* Check configuration of the Modbus command server number

(5x)***** - MQTT command bad syntax
* Ensure the configuration command is in proper json format and does not contain any formatting errors. Copy/paste the contents into a json formatter to determine if any typos exist in the formatting. Example site: [https://jsonlint.com](https://jsonlint.com)
* Ensure the topic of the command conforms to the proper command topic structure

(6x)****** - MQTT command unsupported
* Ensure the register name within the command topic matches a valid config.txt configuration parameter topic
* Ensure the body of the command contains a key / value for "value" : (desiredValue)

(7x)******* - MQTT command value out of range
* Requested value is not within supported range defined in configuration

(8x)******** - Invalid range configuration
* A configuration register is configured for an unknown range definition

## Setup LED Patterns
On setup, a special pattern is used to denote that the controller is beginning its setup routine. This pattern will vary, depending on whether there is an active error. When entering the setup from a "clean" boot, the pattern will appear:
`2 Sec On`
`2 Sec Off`
`2 Sec On`
`2 Sec Off`
However, when re-entering the setup as part of an error recovery, the pattern will be inverted:
`2 Sec Off`
`2 Sec On`
`2 Sec Off`
`2 Sec On`

### Fast Blinks
(5x)***** - Setup complete

### Slow Blinks
(2x)** - P1 module failed to initialize
* Check switch is set to 'base'
* Ensure 24V is provided to controller

(3x)*** - SD Card failed to initialize
* SD card reader hardware is malfunctioning. May need to replace controller

(4x)**** - Failed to load configuration file from SD card
* Ensure SD card is present and fully seated
* Configuration from SD card is loaded at setup. To perform setup again, power cycle the cpu
* Ensure the configuration file is in proper json format and does not contain any formatting errors. Copy/paste the contents into a json formatter to determine if any typos exist in the formatting. Example site: [https://jsonlint.com](https://jsonlint.com)

(5x)***** - Failed to initialized Modbus client
* Check that the MKR485 Arduino board is properly plugged into the P1AM and fully seated
* Ensure the Modbus baud configuration is correct on the SD card
* Please note that this failure is specific to initializing the hardware from configuration. No attempt has been made to read / write registers at this point, so improper configuration of Modbus telemetry / command registers should not cause this.

(6x)****** - Failed to connect to MQTT broker via Ethernet
* If occurs at first boot, ensure MAC address of ethernet for controller is defined in config.txt
* Ensure MQTT broker is online
* Ensure MQTT broker configuration in configuration file matches the available broker
* Due to hardware limitations on the P1AM, only a software reset of the ethernet will take place during error recovery. A full power cycle may be required in rare edge cases. If this occurs frequently, it may be indicative of intermittent hardware faults and the controller should be replaced.

(7x)******* - Failed to publish MQTT telemetry
Troubleshooting will be similar to failed MQTT broker connection, but guarantees that the connection settings were correct at least once
* Ensure all MQTT and Modbus hardware is online
* If this occurs once and then changes reverts to ErrorCode 6, assume that a connection was lost while attempting to publish
* If the app was stable and now this occurs repeatedly, assume hardware on the network has changed to deviate from current configuration of telemetry registers. Update telemetry register configuration or revert the hardware on the network to its original settings

# Development
## P1AM-100
### Unable to connect to serial port
If you are unable to detect the serial port, this can be caused by loading custom code that causes a hard fault. Double click the 'RESET' button and the controller will enter boot loader mode. The serial port should be available again, although some operating systems will change the serial port name. Search your code for errors causing the fault and re-download to the controller.