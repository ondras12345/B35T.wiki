The multimeter uses serial at 9600 baud. It periodically (cca 0.5 s) sends messages containg the measured value, units and mode.

A captured message looks like this (see [How to capture raw data](https://github.com/ondras12345/B35T/wiki/How-to-capture-raw-data)):
```
HEX: 2B 32 37 34 36 20 34 31 00 40 80 1B 0D 0A
Text: +2746 41\0@\x80\x1B\r\n
```

**Note:** The first few messages after initial zeros and multimeter identification (`B35T_V1` in my case) don't seem to make sense, so the library just skips them (`_ser_sync()` function).

I took the info about the communication protocol here:  
* https://hackaday.io/project/12922-bluetooth-data-owon-b35t-multimeter#menu-description  
* https://github.com/granzscientific/b35t-reader

There should be some useful info here, too, but I haven't looked into that yet:
* https://github.com/reaper7/M5Stack_BLE_client_Owon_B35T/blob/master/M5Stack_BLE_client_Owon_B35T.ino