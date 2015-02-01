**`void gpiSetMode(uint8_t nPin, GPI_MODE_TYPE nMode);
`**

Configure the mode of a GPI pin


**Parameters**

>**nPin** Index of the GPI pin

>**nMode** Mode to set (see GPI_MODE_TYPE)


**TODO**

GPI_MODE_INPUT_PULLDOWN does not work. Reported to Espressif on github issue #16

***
**`void gpiSetInterrupt(uint8_t nPin, GPI_INT_TYPE nType);
`**

Set the interrupt type for a GPI pin


**Parameters**

>**nPin** GPI pin to configure

>**nType** Interrupt type (see GPI_INT_TYPE)


**TODO**

Should gpiSetInterrupt be renamed to avoid ambiguity with configuring the overall interrupt mechanism and handlers?

***
**`bool gpiRead(uint8_t nPin);
`**

Read a GPI input value


**Parameters**

>**nPin** Index of the GPI pin


**Returns**

><i>bool</i> True if GPI pin is high


***
**`uint32_t gpiReadAll();
`**

Get the value of all GPI input pins


**Returns**

><i>uint32</i> Value of all GPI inputs and strapping bits (?) presented as bitwise flags


***
**`void gpiWrite(uint32_t nPin, bool bValue);
`**

Set a GPI output value


**Parameters**

>**nPin** Index of the GPI pin

>**bValue** Value to set GPI pin to


Set pin to output mode before calling this function


***
**`void gpiEnablePullup(uint8_t nPin);
`**

Enable internal pull-up resistor


**Parameters**

>**nPin** GPI pin


**TODO**

Do we require the ability to change the pull-up resistor configuration separate to configuring the pin mode?

***
**`void gpiDisablePullup(uint8_t nPin);
`**

Disable internal pull-up resistor


**Parameters**

>**nPin** GPI pin


**TODO**

Do we require the ability to change the pull-up resistor configuration separate to configuring the pin mode?

***
**`void gpiSetInterruptHandler(void *pFunction);
`**

Register an event handler for GPI interrupts


**Parameters**

>**pFunction** Pointer to the event handler (callback) function


Each interrupt must be acknowledged by calling gpiAckInt. No further events will be generated until this is done.

Handler accepts one argument: uint32_t which is a bitwise mask of pending GPI interrupts (one bit per pin)


***
**`void gpiAckInt(uint8_t nPin);
`**

Acknowledge interrupt


**Parameters**

>**nPin** The pin whose interrupt to acknowledge


Must call this function after a GPI interrupt before further GPI interrupts will occur


***
**`uint32_t gpiGetPendingInterrupts();
`**

Gets pending GPI interrupts


**Returns**

><i>uint32_t</i> Bitwise mask of pending GPI interrupts


***
**`void gpiEnableWakeOnInt(uint8_t nPin);
`**

Enable wake-up on a GPI interrupt


**Parameters**

>**nPin** Index of GPI pin to trigger wake-up


Only high level and low level interrupts can be used for wake-up


***
**`void gpiDisableWakeOnInt(uint8_t nPin);
`**

Disable wake-up on a GPI interrupt


**Parameters**

>**nPin** Index of GPI pin


***
**`void gpiSetPwm(uint8_t nPin, uint16_t nFreq, uint8_t nWidth);
`**

Set the PWM output value


**Parameters**

>**nPin** Index of GPI pin

>**nFreq** PWM frequency

>**nWidth** PWM width


***
**`void gpiSetPwmPeriod(uint8_t nPeriod);
`**

Set the PWM period


**Parameters**

>**nPeriod** Period of PWM


***
