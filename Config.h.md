In this file the configuration options are stored.
It is the only file (beside the main project file *AMOR_ardino.ino*), which needs to be edited, or at least checked.

Example configuration file is generously commented, there are examples of every possible configuration, together with its default value. If you feel need to chage it, just uncomment the example option and modify it.

Most of its options are related to modules. You can find documentation for these options under pages dedicated to the modules.

Here is the description of general options

# Language
`#include "lang_en.h"`

currently two languages are available - English (*lang_en.h*) and Czech (*lang_en.h*)

# Debug messages
If your AMOR is not working the way you expect, you can turn on additional debug messages. There are plenty of them, they print in detail, what exactly is AMOR doing and they can help you to find the mistake. Just uncomment following line

`#define DEBUG`

After you tune AMOR and everything works fine, comment this line back. You will get smaller arduino program. Also it will not spoil the output on serial line / serial line commanding the esp8266 wifi module.