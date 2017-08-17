# Packet Structure
 ## Data Types
  * int  : 4 byte signed integer
  * long : 8 byte signed integer

 ## Structure
  * Packet type    : int <br> Explain packet type.

  * Data size      : long <br> packet data size.

  * Extra data bit : long <br> extra data bits. (Reversed)

 ## Packet types
  * 1 ~ 2    : SSocket Protocol Reverse <br> SSocket key exchange packet type.

  * 3        : Data <br> Any data.

  * 4 ~ 9999 : SSocket Protocol Reversed.

  * 10000~   : User defined pakcet type. <br> free space.

 ## Extra data bit
  * 1 << 1           : Start Segmentation Send.
  * 1 << 2           : Segment Packet.
  * 1 << 3 ~ 1 << 24 : SSocket Protocol Reversed.
  * 1 << 25 ~        : User defined extra data bit.