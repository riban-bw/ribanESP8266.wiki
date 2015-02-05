#Introduction
ribanESP8266 is a library that provides simple access to Espressif [ESP8266](ESP8266) micro-controller hardware. It is based on the Espressif IOT RTOS SDK but removes the heavy dependency on cascaded pre-processor define statements which some integrated design environments do not handle well.

Not all elements are fully implemented. See the [roadmap](Roadmap) for details of progress.

#How to use
* Place the libribanesp8266.a file in the SDK lib directory
* Add the header location to the makefile include path or copy the headers to an location already within the include path
* Access the global C functions from your project (see some [code examples](Code examples))
* Compile as usual

#Documentation
The header files have javadoc style documentation describing each function. This is also available on this wiki:

[General Purpose Interface (GPI)](GPI Documentation)

[Analogue to Digital Converter (ADC)](ADC Documentation)

[Universal Asynchronous Receive Transmit (UART)](UART Documentation)

[Hardware register manipulation and miscellaneous functions](ESP Documentation)

[One-wire interface](Onewire Documentation)
