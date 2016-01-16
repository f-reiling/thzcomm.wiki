This project is used for development of a java/udp server interface for the heatpump thz403 manufactured by tecalor.
As other models use the same interface, the software may also be used with other models.

The general goal of the project is to provide an UDP interface for status values of the heat pump.
The available status values can be modified using a configuration file without recompiling the software.


General setup:

thz403 ---<<RS232>>--- server(+thzcomm) ---<<UDP>>--- client
