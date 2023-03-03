# What it does
Basic module for connection to the physical OpenTherm adapter.

Operates the OpenTherm adapter, listens for incoming OpenTherm messages and forwards them to the parent *OTchannel* modules.

# Linked config options
## Hardware pins
On which the OpenTherm adapter is connected.
```
#define THERMOSTAT_IN 2
#define THERMOSTAT_OUT 4
#define BOILER_IN 3
#define BOILER_OUT 5
```

Pins 2 - 4 and 3 - 5 are standard pins, when the classical Arduino UNO is used. AMOR should be able to run also on Wemos boards, where the pins are different. Wemos boards with AMOR are not tested at the moment.
