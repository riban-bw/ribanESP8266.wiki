Some examples of using the ribanEsp8266 library.

# Configure GPI pins

```
//Configure pin 12 as an input
gpiSetMode(11, GPI_MODE_INPUT);
//Configure pin 13 as an input with pull-up resistor
gpiSetMode(12, GPI_MODE_INPUT_PULLUP);
//Configure pin 14 as an output
gpiSetMode(13, GPI_MODE_OUTPUT);
//Configure pin 15 as an output with open drain 
gpiSetMode(14, GPI_MODE_OUTPUT_OD);
//Configure pin 15 as an output with PWM
gpiSetMode(15, GPI_MODE_OUTPUT_PWM);
```

#Read GPI inputs

```
//Get value of GPI input on pin 11
bool bValue = gpiRead(11);
```

#Set GPI outputs

```
//Assert GPI output on pin 13
gpiWrite(13, true);
//Clear GPI output on pin 14
gpiWrite(14, false);
```

#Set the PWM value of an output

```
//Fade output 15 from full scale value to zero
uint32_t nValue;
for(nValue = 1024, nValue == 0; --nValue)
    gpiSetPwmPeriod(nValue);
```

#Configure GPI interrupt

```
//Event handler function for GPI interrupt events - call it whatever you want
void onGpiInterrupt()
{
  //Check which GPI interrupts have triggered
  uint32_t nMask = gpiGetTriggeredInterrupts();
  //Iterate through each pin 0 - 15
  uint8_t nPin;
  for(nPin = 0; nPin < 16; ++nPin)
  {
    //Check if this pin has triggered interrupt
    if((nMask & BIT(nPin)) == BIT(nPin))
    {
      //Add code to run on interrupt of this pin...
      printf("Interrupt on pin %d\n", nPin);
      //Acknowledge interrupt to allow it to retrigger
      gpiAckIntr(nPin);
    }
  }
}

...
//Enter this code in your initialisation or appropriate place

//Set the event handler for GPI interrupt events
gpiSetInterrupthandler(onGpiInterrupt);
//Configure GPI pin 14 as an input with pull-up resistor to ensure it is normally high
gpiSetMode(14, GPI_MODE_INPUT);
//Configure GPI pin 14 to trigger interrupt on negative edge, i.e. when level goes from high to low
gpiSetInterrupt(g_nPin, GPI_INTR_NEGEDGE);
```

