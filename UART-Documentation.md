**`void uartWaitTxFifoEmpty(UART_Port nUart, uint8_t nThreshold);
`**

Wait for the UART Tx FIFO buffer to empty


**Parameters**

>**nUart** Index of the UART port (0 | 1)

>**nThreshold** Quantity of bytes in buffer to fall below before returning


Blocks until threshold reached

Returns immediately if Tx flow control enabled


***
**`void uartResetFifo(UART_Port nUart);
`**

Reset Tx and Rx FIFO buffers


**Parameters**

>**nUart** UART number (0 | 1)


***
**`void uartClearInterruptStatus(UART_Port nUart, uint32_t nMask);
`**

Clear interrupt statuses


**Parameters**

>**nUart** UART number (0 | 1)

>**nMask** Bitwise mask of interrupts to clear


***
**`void uartEnableInterrupts(UART_Port nUart, uint32_t nMask);
`**

Enable interrupts


**Parameters**

>**nUart** UART number (0 | 1)

>**nMask** Bitwise mask of interrupts to enable


***
**`void uartDisableInterrupts(UART_Port nUart, uint32_t nMask);
`**

Disable interrupts


**Parameters**

>**nUart** UART number (0 | 1)

>**nMask** Bitwise mask of interrupts to disable


**TODO**

This was not in the original example - is it valid?

***
**`void uartSetInterruptHandler(void *pFunction);
`**

Set the event handler (callback function) to handle UART interrupt events


**Parameters**

>**pFunction** Pointer to the event handler function


**TODO**

Should there be a global setInterruptHandler(nType, pFunction) rather than individual ones for each type (GPI, UART, etc)?

***
**`void uartInit(UART_Port nUart, uint32_t nBitrate, void* pEventHandler);
`**

Initialise UART with default settings


**Parameters**

>**nUart** UART number (0 | 1)

>**nBitrate** Baud rate (300 - 3686400)

>**pEventHandler** Pointer to a function to handle UART interrupt events or NULL for no change


Sets parameters 8 bits, no parity, 1 stop bit, no hardware flow control


***
**`void uartSendChar(UART_Port nUart, char nChar);
`**

Send character to UART


**Parameters**

>**nUart** UART number (0 | 1)

>**nChar** Character to send


Blocks until space in Tx buffer available


***
**`void uartSend(UART_Port nUart, uint8_t *pBuffer, uint16_t nLen);
`**

Send data to UART from byte buffer (array)


**Parameters**

>**nUart** UART number (0 | 1)

>**pBuffer** Pointer to send buffer

>**nLen** Quantity of bytes to send


***
**`void uartPrint(UART_Port nUart, const char *pString);
`**

Print null terminated string (c-string) to UART


**Parameters**

>**nUart** UART number (0 | 1)

>**pString** Pointer to null terminated string


***
**`void uartPrintln(UART_Port nUart, const char *pString);
`**

Print null terminated string (c-string) to UART with end of line characters


**Parameters**

>**nUart** UART number (0 | 1)

>**pString** Pointer to null terminated string


End of line characters are newline + carriage return


***
**`void uartSetWordLength(UART_Port nUart, UART_WordLength nLen);
`**

Set UART word length


**Parameters**

>**nUart** UART number (0 | 1)

>**nLen** Word length (see UART_WordLength)


***
**`void uartSetStopBits(UART_Port nUart, UART_StopBits nBits);
`**

Set UART stop bits


**Parameters**

>**nUart** UART number (0 | 1)

>**nBits** Quantity of stop bits (see UART_StopBits)


***
**`void uartSetParity(UART_Port nUart, UART_ParityMode nMode);
`**

Set UART parity


**Parameters**

>**nUart** UART number (0 | 1)

>**nMode** Parity mode (see UART_ParityMode)


***
**`void uartSetBaudrate(UART_Port nUart, uint32_t nRate);
`**

Set UART baud rate


**Parameters**

>**nUart** UART number (0 | 1)

>**nRate** Baud rate (0 for automoatic baud detection)


***
**`void uartSetFlowCtrl(UART_Port nUart, UART_HwFlowCtrl nFlow, uint8 nRxThreshold);
`**

Set UART flow control


**Parameters**

>**nUart** UART number (0 | 1)

>**nFlow** Flow control method flags (see UART_HwFlowCtrl)

>**nRxThreshold** Receive threshold (only used if UART_HardwareFlowControl_RTS bit set in nFlow)


***
**`void uartSetSignalInvert(UART_Port nUart, UART_INVERT_FLAGS nMask) ;
`**

Invert signal levels


**Parameters**

>**nUart** UART number (0 | 1)

>**nMask** Bitwise mask of signals to invert (see UART_INVERT_FLAGS)


***
**`void uartSetRxTimeoutThreshold(UART_Port nUart, uint32_t nThreshold);
`**

Set threshold for receive timeout


**Parameters**

>**nUart** UART number (0 | 1)

>**nThreshold** Duration of timeout to trigger interrupt


**TODO**

Document units of threshold

***
**`void uartSetTxFifoEmptyThreshold(UART_Port nUart, uint32_t nThreshold);
`**

Set threshold for transmit buffer empty interrupt to trigger


**Parameters**

>**nUart** UART number (0 | 1)

>**nThreshold** Quantity of bytes in buffer to trigger event


***
**`void uartSetRxFifoFullThreshold(UART_Port nUart, uint32_t nThreshold);
`**

Set threshold for receive buffer full interrupt to trigger


**Parameters**

>**nUart** UART number (0 | 1)

>**nThreshold** Quantity of free bytes in buffer to trigger event


***
**`void uartDeleteMe(UART_Port nUart);
`**

Dummy function to test linking only used functions


**TODO**

Remove uartDeleteMe when linking working correctly

***
