|  Service Name  |  Service ID  |  Char. Name       |  Char. ID  |  Char. Value                                                     | 
|----------------|--------------|-------------------|------------|------------------------------------------------------------------| 
|  **Metering**  |   0xBB30     |  Power            |  0xCC1E    | id(uint8), flags(uint8), sensorValue(float), units(string)       |
|                |              |  Current          |  0xCC13    | id(uint8), flags(uint8), sensorValue(float), units(string)       |
|                |              |  Metering Conf.   |  0xBB31    | config(boolean)                                                  |
|                |              |  Metering Peri.   |  0xBB32    | period(uint8)                                                    |
|  **Relay**     |   0xBB40     |  Power Control    |  0xCC0E    | id(uint8), flags(uint8), onOff(boolean)                          |
|  **PIR**       |   0xBB90     |  Presence Sensor  |  0xCC06    | id(uint8), flags(uint8), dInState(boolean), sensorType(string)   |
|  **DIN**       |   0xBB00     |  Digital Input    |  0xCC00    | id(uint8), flags(uint8), dInState(boolean)                       |
|  **AIN**       |   0xBB10     |  Analogue Input   |  0xCC02    | id(uint8), flags(uint8), aInCurrValue(float), sensorType(string) |
|                |              |  AIN Conf.        |  0xBB11    | config(boolean)                                                  |
|                |              |  AIN Peri.        |  0xBB12    | period(uint8)                                                    |
