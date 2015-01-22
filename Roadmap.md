The plan is to have all hardware elements of the ESP8266 accessible via this library. This may take some time due to the quantity of code to write and the lack of full documentation from Espressif. Below are listed the tasks to complete this goal.

* Build system
 * Makefile based build - complete
 * Automatically document functions in wiki - complete
 * Build modular library, allowing reduction of code size in end application - not started
* GPI digital input and output - in progress
 * Digital Inputs - complete
 * Enable / disable internal pull-up resistor - complete
 * Enable / disable internal pull-down resistor - complete
 * Configure interrupts - not started
 * Digital Output - in progress
  * Open drain or push-pull - complete
  * Sigma-delta PWM - no started
* Analogue input - not started
* UART control - initial work not yet committed to github
* Power management (sleep modes) - not started
 * Off
 * Deep sleep
 * Sleep
 * Wakeup
 * On
* WiFi management - not started (may not be required)
* Health monitoring - not started
 * Temperature
 * Watchdog
* EEPROM access - not started
* Serial interfaces
 * UART - in progress
 * SDIO - not started
 * SPI - not started
 * I2C - not started
