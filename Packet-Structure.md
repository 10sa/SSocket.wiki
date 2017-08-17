# Packet Structure
 ## Data Types
  * int  : 4 byte signed integer
  * long : 8 byte signed integer

 ## Structure
  * Packet type    : int <br> Explain packet type.

  * Data size      : long <br> packet data size.

  * Extra data bit : long <br> extra data bits. (Reversed)

 ## Packet types
  * 1 ~ 2 : SSocket Protocol Reverse <br> SSocket key exchange packet type.

  * 3     : Data <br> Any data.