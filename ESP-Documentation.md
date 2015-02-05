**`uint32_t readReg(uint32_t nRegister);
`**

Read from a register


**Parameters**

>**nRegister** The register to read


**Returns**

><i>uint32_t</i> Value read from register


***
**`void writeReg(uint32_t nRegister, uint32_t nValue);
`**

Write to a value to a register


**Parameters**

>**nRegister** The register to read

>**nValue** The value to write to the register


***
**`void clearRegBits(uint32_t nRegister, uint32_t nMask);
`**

Clear bits within register


**Parameters**

>**nRegister** The register to modify

>**nMask** Bitwise mask of bits to clear


Set bits in nMask that should be cleared - other bits are unchanged


***
**`void setRegBits(uint32_t nRegister, uint32_t nMask);
`**

Set bits within register


**Parameters**

>**nRegister** The register to modify

>**nMask** Bitwise mask of bits to set


Set bits in nMask that should be set - other bits are unchanged


***
**`void setRegBitsShifted(uint32_t nRegister, uint32_t nValue, uint32_t nMask, uint8_t nShift);
`**

Set a range of bits within a register


**Parameters**

>**nRegister** The register to modify

>**nValue** The value of the bits to set, right justified

>**nMask** Bitwise mask of the bits to modify, right justified, i.e. presented as LSBs

>**nShift** How far left to shift the mask and value


This function takes a value, shifts it by a specified number of bits and sets that range within a register


**TODO**

setRegBitsShifted is implemented to use the Espressif method of defining register content. Will not be required when bitmaps are defined for each register.

***
**`uint32_t getRegBitsShifted(uint32_t nRegister, uint32_t nMask, uint8_t nShift);
`**

Get a range of bits within a register


**Parameters**

>**nRegister** Register to extract bits from

>**nMask** Bitwise mask of the bits to modify, right justified, i.e. presented as LSBs

>**nShift** How far left to shift the mask and value


**Returns**

><i>uint32_t</i> Extracted value shifted to baseband


***
**`void setPinFunction(uint8_t nPin, uint32_t nFunction);
`**

Set the function / mode for a input / output pin


**Parameters**

>**nPin** Input /output pin

>**nFunction** Function (or mode) to select for pin


***
**`void enableInterrupts(uint8_t nType);
`**

Enable interrupts


**Parameters**

>**nType** The interrupt type to enable (see INTR_TYPE)


***
**`void disableInterrupts(uint8_t nType);
`**

Disable interrupts


**Parameters**

>**nType** The interrupt type to disable


***
**`void usleep(uint16_t nDelay);
`**

Delay processing


**Parameters**

>**nDelay** Quantity of microseconds to delay


***
