| I/O Pin |   GPI  |  SPI | H SPI |     UART0     |     UART1     |        I2S        |    SD   |   MT  |     Other    |
|:-------:|:------:|:----:|:-----:|:-------------:|:-------------:|:-----------------:|:-------:|:-----:|:------------:|
|    0    |  GPI 0 |  CS2 |       |               |               |                   |         |       | Clock output |
|    1    |  GPI 1 |  CS1 |       |    Tx Data    |               |                   |         |       |  CLK_RTC_BK  |
|    2    |  GPI 2 |      |       | Tx Data Break | Tx Data Break |         WS        |         |       |              |
|    3    |  GPI 3 |      |       |    Rx Data    |               |    Output data    |         |       |  CLK_XTAL_BK |
|    4    |  GPI 4 |      |       |               |               |                   |         |       |   CLK XTAL   |
|    5    |  GPI 5 |      |       |               |               |                   |         |       |    CLK RTC   |
|    6    |  GPI 6 |  CLK |       |               |      CTS      |                   |  Clock  |       |              |
|    7    |  GPI 7 | MISO |       |               |    Tx Data    |                   |  Data 0 |       |              |
|    8    |  GPI 8 | MOSI |       |               |    Rx Data    |                   |  Data 1 |       |              |
|    9    |  GPI 9 |  HD? |   HD  |               |               |                   |  Data 2 |       |              |
|    10   | GPI 10 |  WP? |   WP  |               |               |                   |  Data 3 |       |              |
|    11   | GPI 11 |  CS0 |       |               |      RTS      |                   | Command |       |              |
|    12   | GPI 12 |      |  MISO |      DTR      |               |     Input data    |         |   DI  |              |
|    13   | GPI 13 |      |  MOSI |      CTS      |               |     Bit clock     |         | Clock |              |
|    14   | GPI 14 |      |  CLK  |      DSR      |               | Input word select |         |   MS  |              |
|    15   | GPI 15 |      |  CS0  |      RTS      |               |  Output bit clock |         |   DO  |              |