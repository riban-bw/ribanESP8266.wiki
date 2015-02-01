The plan is to have all hardware elements of the ESP8266 accessible via this library. This may take some time due to the quantity of code to write and the lack of full documentation from Espressif. Below are listed the tasks to complete this goal.

* Build system
 * Makefile based build - complete
 * Automatically document functions in wiki - complete
 * Build modular library, allowing reduction of code size in end application - not started
* GPI digital input and output - in progress
 * Digital Inputs - complete
 * Enable / disable internal pull-up resistor - complete
 * Enable / disable internal pull-down resistor - complete
 * Configure interrupts - in progress
 * Digital Output - in progress
  * Open drain or push-pull - complete
  * Sigma-delta PWM - no started
* Analogue input - done
* UART control - done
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
 * UART - done
 * SDIO - not started
 * SPI - not started
 * I2C - not started
 * I2S - not started
* Secure Digital (SD) - not started
* Real Time Clock - not started

The roadmap is a list of elements that I discover and think should be implemented. The rate at which these get implemented is dependent on availability of effort, requirement in projects and enthusiasm. The elements that I am currently working on for current or pending projects are:

* GPI
* Analogue input
* RTC
* DS18B20 1-wire temperature sensor (will need software driver)
* Wifi


