**`void gpiSetMode(uint8_t nPin, GPI_MODE_TYPE nMode);
`**

Configure the mode of a GPI pin


**Parameters**

>**nPin** Index of the GPI pin

>**nMode** Mode to set (see GPI_MODE_TYPE)


GPI16 only supports GPI_MODE_INPUT and GPI_MODE_OUTPUT


**TODO**

GPI_MODE_INPUT_PULLDOWN does not work. Reported to Espressif on github issue #16

***
**`void gpiSetInterrupt(uint8_t nPin, GPI_INT_TYPE nType);
`**

Set the interrupt type for a GPI pin


**Parameters**

>**nPin** GPI pin to configure (0 - 15)

>**nType** Interrupt type (see GPI_INT_TYPE)


This function also enables GPI interrupts globally (see enableInterrupts)

Interrupts are not supported on GPI 16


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

Handler function has no parameters: void onGpiInt(); Use gpiGetTriggeredInterrupts to identify which interrupts have triggered.

Call gpiAckInt to acknowledge interrupts


***
**`void gpiAckIntr(uint8_t nPin);
`**

Acknowledge interrupt


**Parameters**

>**nPin** The pin whose interrupt to acknowledge


Must call this function after a GPI interrupt before further GPI interrupts will occur


***
**`uint32_t gpiGetTriggeredInterrupts();
`**

Gets triggered GPI interrupts


**Returns**

><i>uint32_t</i> Bitwise mask of pending GPI interrupts (pins 0 - 15)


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
**`void gpiSetPwmPeriod(uint8_t nPeriod);
`**

Set the PWM period


**Parameters**

>**nPeriod** Period of PWM


***
**`void gpiWritePwm(uint8_t nValue);
`**

Write the value of the sigma delta PWM


**Parameters**

>**nValue** PWM intensity


***
**`void gpiEnablePwm();
`**

Global enable of PWM


***
**`void gpiDisablePwm();
`**

Global disable of PWM


***
