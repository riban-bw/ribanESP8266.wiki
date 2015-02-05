**`void onewireInit(uint8_t nPin, ONEWIRE_POWER_MODE nPowerMode);
`**

Initialise a one wire interface


**Parameters**

>**nPin** The pin used for the one wire interface

>**nPowerMode** Power mode for bus (see ONEWIRE_POWER_MODE)


Configures the specified pin as an input with pull-up resistor

If using parasite power mode, no bus activity is permitted during temperature conversion in DS18B20 devices


**TODO**

It is possible to automatically detect parasite power mode devices

***
**`bool onewireReset(uint8_t nPin);
`**

One wire reset function.


**Parameters**

>**nPin** The pin used for the one wire interface


**Returns**

><i>bool</i> True on failure


Waits up to 250uS for the bus to go high. If not then it is broken or shorted and we return a 0;

This is the first step in the three step process to access devices


***
**`bool onewireIsParasite();
`**

Checks for parasite power mode devices


**Returns**

><i>bool</i> True if any devices detected using parasite power mode


***
**`void onewireWriteBit(uint8_t nPin, bool bValue);
`**

Write a single bit


**Parameters**

>**nPin** The pin used for the one wire interface

>**bValue** The value of the bit to write


***
**`bool onewireReadBit(uint8_t nPin);
`**

Read a single bit


**Parameters**

>**nPin** The pin used for the one wire interface


**Returns**

><i>bool</i> Value of bit read


***
**`void onewireWriteByte(uint8_t nPin, uint8_t nValue);
`**

Write a byte


**Parameters**

>**nPin** The pin used for the one wire interface

>**nValue** The value to write


***
**`uint8_t onewireReadByte(uint8_t nPin);
`**

Read a byte


**Parameters**

>**nPin** The pin used for the one wire interface


**Returns**

><i>uint8_t</i> Value read


***
**`void onewireCrcReset();
`**

Resets the CRC checksum generator


***
