This approach alters msp messages going out to the specified UART to
be compatible with DJI goggles (Betaflight). This way you can still
use the iNav Configurator on your regular UART.

At compile time you define which UART the AirUnit is connected to.
msp_serial.c (line 69).  I was using UART1.  It would be nice to
create a CLI command to do this at runtime.

`djiUartIndex = findSerialPortIndexByIdentifier(SERIAL_PORT_USART1);`

The DJI OSD does not currently support Speed or Altitude, so d3ngit
came up with the idea to shove those values into the [CRAFT_NAME].
If you want to see Speed and Altitude, use the OSD editor to
enable Craft_name and position it.  Currently hard coded to MPH and feet.

The flight modes don't exactly match right now. Will fix soon.

These are the MSP messages that needed tweaks.
* MSP_FC_VERSION
* MSP_STATUS
* MSP_STATUS_EX
* MSP_ALTITUDE
* MSP_ANALOG
* MSP_RC_TUNING (not needed for OSD?)
* MSP_RAW_GPS
* MSP_BATTERY_STATE (had to add)
* MSP_OSD_CONFIG (was the biggest change)
* MSP_FILTER_CONFIG (don't output anything)
* MSP_PID_ADVANCED (not needed for OSD?)
* MSP_RTC
* MSP_NAME (hack to hold speed/altitude)
