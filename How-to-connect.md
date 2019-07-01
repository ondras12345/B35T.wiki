1. Open **Device Manager**, expand COM ports category if it exist
1. Use the standard Windows routine to connect to **connect to the multimeter via Bluetooth** (I tested it with Windows 10 only).
1. Look at the Device Manager window to see which **COM port has been added** (in my case, the mutimeter has 2 COM ports, but I think it doesn't matter which one I choose)
1. Pass the COM port identifier to B35T class constructor (eg. `dmm = B35T.B35T('COM19')`) or to the connect command if you are using B35T_reader.py CLI interface (eg. `connect COM19`)