Some examples on using the ribanEsp8266 library.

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