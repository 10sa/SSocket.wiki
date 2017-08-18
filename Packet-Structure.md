# Packet Structure
 ## Data Types
  * int  : 4 byte signed integer
  * long : 8 byte signed integer

 ## Structure
  * Packet type    : int <br> Explain packet type.

  * Data size      : long <br> packet data size.

  * Extra data bit : long <br> extra data bits.

 ## Packet types
  ### SSocket Protocol
   * 1 : Server Hello <br> Packet type for plaintext key exchange between server and client.

   * 2 : Client Hello <br> Packet type for plaintext key exchange between server and client.

   * 3 : Data <br> Packet type for data transmission.

   * 4 ~ 9999 : Reserved.

  ### Free space
   * 10000~ : User defined pakcet type. <br> free space.

 ## Extra data bit
  ### SSocket Protocol
   * 1 : Start Segmentation send.
   * 1 << 1 : Segment Packet.
   * 1 << 2 ~ 1 << 23 : Reserved.
  ### Free space
   * 1 << 24 ~        : User defined extra data bit.