##My Headers
---
`mySetup.h`  
`void setup(int opts);`  
'opts' is a "binary" number. 'opts' currently allows 01, 10, 11.  
Bit order is as follows...  
[SET/RESET enum] [Disable Watchdog]  
ie. otps = 01 only disables the watchdog timer
**At this point in time 01 is the only valid case.**
