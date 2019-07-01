If you are interested in the communication protocol, you may want to take a look at the data the meter transmits.

You can use many different tools to accomplish this, but I chose **PuTTY** for this tutorial.

1. Download [PuTTY](https://www.putty.org/) and execute it
1. Expand the _Session_ category and open _Logging_
1. In the _Session logging_ radio button select _All session output_
1. Click the _Browse_ button under _Log file name_ label and choose where do you want the log file to be stored
![](https://github.com/ondras12345/B35T/blob/master/images/wiki/PuTTY_logging.png)
1. Go back to _Session_, choose _Connection type_ _Serial_
1. Fill in the _Serial line_ and _Speed_ TextBoxes (eg. COM19; 9600 baud) (see [How to connect](https://github.com/ondras12345/B35T/wiki/How-to-connect))
1. Click the _Open_ button. The information is now being recorded to the log file you chose
1. After you are done recording, close the putty window
1. Open the file with a HEX editor to see all the data the multimeter sent (it would't make sense in text mode because it contains non-printable characters. You can use [PSPad editor](http://www.pspad.com/en/) - it's free and offers both text and HEX editor)

A captured message looks like this:
```
HEX: 2B 32 37 34 36 20 34 31 00 40 80 1B 0D 0A
Text: +2746 41\0@\x80\x1B\r\n
```
See [Communication protocol](https://github.com/ondras12345/B35T/wiki/Communication-protocol) for info about decoding the message.

**Note:** The first few messages after initial zeros and multimeter identification (`B35T_V1` in my case) don't seem to make sense, so the library just skips them (`_ser_sync()` function).