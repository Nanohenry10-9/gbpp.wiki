Here are listed some documents and other places which were of great help (and still are!) when working on and debugging gbpp.

* Pastraiser's opcode table<br>
http://www.pastraiser.com/cpu/gameboy/gameboy_opcodes.html<br>
This is my main resource for checking what operation an unknown opcode refers to. It is simple, compact and yet very informative. However, there are some mistakes, such as opcodes E2h and F2h being actually 1 cycle long (instead of 2).

* The ultimate Game Boy talk<br>
https://www.youtube.com/watch?v=HyzD8pNlpwI<br>
This talk from 33C3 provides a great visual explanation of all of the components of the Game Boy without going into too much detail. It is also the most accurate source of information I found for how the pixel FIFO works.

* Pan Docs<br>
http://gbdev.gg8.se/wiki/articles/Pan_Docs<br>
The Pan Docs explain everything very technically and for example lists all the memory addresses for I/O registers.

* Game Boy: Complete Technical Reference<br>
https://gekkio.fi/files/gb-docs/gbctr.pdf<br>
This document clearly explains the features and opcodes in the Game Boy's processor complete with pseudo-code samples. However, it is incomplete (WIP) and is missing most of the instructions.