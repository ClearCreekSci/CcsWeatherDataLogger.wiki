<-- [Back to weather data logger electronics](https://github.com/ClearCreekSci/CcsWeatherDataLogger/tree/main/electronics)

## Wiring Diagram

The two diagrams below indicate how the pins on the Raspberry Pi Zero should be connected to the pins on the Adafruit BME280. The first diagram shows how to connect the two boards using the Adafruit STEMMA QT/Qwiic cables. The second diagram shows how to connect the two boards using jumper wires, either female-to-female or soldered depending on whether or not you have headers soldered to the boards.

### With Adafruit STEMMA QT/Qwiic Cable

Note that the Qwiic cable is keyed to only fit the socket in one direction.



```

                 +---------------------------------------+
                 |               BME280                  |
                 +-----+                           +-----+ 
  |--------------+ GND |                           | SCK +
  |          +---+ VIN |                           | SDI +
  |       +--|---+ SDI |                           | VIN +
  |    +--|--|---+ SCK |                           | GND +
  |    |  |  |   +-----+                           +-----+
  |    |  |  |   |                                       |
  |    |  |  |   |                                       |
  |    |  |  |   |       V   3   G   S   S   S           |
  |    |  |  |   |       I   V   N   C   D   D   C       |
  |    |  |  |   |       N   O   D   K   O   I   S       |
  |    |  |  |   |       o   o   o   o   o   o   o       |
  |    |  |  |   +---------------------------------------+
  |    |  |  |
  |    |  |  |
  |    |  |  |                           
  |    |  |  |                          
  |    |  |  |                            
  +----|--|--|----------------------------+
       |  |  |                            |
       |  |  |                            |
       |  |  |      +----------------+    |
       |  |  +------|o 1 3.3v  5v 2 o|    |
       |  +---------|o 3 SDA   5v 4 o|    |
       +------------|o 5 SCL  GND 6 o|----+
                    |o 7          8 o|
                    |o 9         10 o|
                    |o 11        12 o|
                    |o 13        14 o|
                    |o 15        16 o|
                    |o 17        18 o|
                    |o 19        20 o|
                    |o 21        22 o|
                    |o 23        24 o|
                    |o 25        26 o|
                    |o 27        28 o|
                    |o 29        30 o|
                    |o 31        32 o|
                    |o 33        34 o|
                    |o 35        36 o|
                    |o 37        38 o|
                    |o 39        40 o|
                    +----------------+
                    Raspberry Pi Header Pins
```


### With jumper wires (female to female or soldered if not using headers)
```
         +---------------------------------------+
         |               BME280                  |
         +-----+                           +-----+ 
         + GND |                           | SCK +
         + VIN |                           | SDI +
         + SDI |                           | VIN +
         + SCK |                           | GND +
         +-----+                           +-----+
         |                                       |
         |                                       |
         |       V   3   G   S   S   S           |
         |       I   V   N   C   D   D   C       |
         |       N   O   D   K   O   I   S       |
         |       o   o   o   o   o   o   o       |
         +-------+-------+---+-------+-----------+
                 |       |   |       |
                 |       |   |       |
                 |       |   |       |
                 |       |   |       |
       +---------+       |   |       |
       |                 |   |       |
       |  +--------------|---|-------+
       |  |              |   |
       |  |  +-----------|---+
       |  |  |           |
       |  |  |           +----------------+
       |  |  |                            |
       |  |  |      +----------------+    |
       +--|--|------|o 1 3.3v  5v 2 o|    |
          +--|------|o 3 SDA   5v 4 o|    |
             +------|o 5 SCL  GND 6 o|----+
                    |o 7          8 o|
                    |o 9         10 o|
                    |o 11        12 o|
                    |o 13        14 o|
                    |o 15        16 o|
                    |o 17        18 o|
                    |o 19        20 o|
                    |o 21        22 o|
                    |o 23        24 o|
                    |o 25        26 o|
                    |o 27        28 o|
                    |o 29        30 o|
                    |o 31        32 o|
                    |o 33        34 o|
                    |o 35        36 o|
                    |o 37        38 o|
                    |o 39        40 o|
                    +----------------+
                   Raspberry Pi Header Pins
```

<-- [Back to weather data logger electronics](https://github.com/ClearCreekSci/CcsWeatherDataLogger/tree/main/electronics)

