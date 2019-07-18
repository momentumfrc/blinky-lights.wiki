Using NeoPixels on the robot can make for great bling.  The problem is that the critical timing requirements for sending NeoPixel data makes them impossible to connect directly to the RoboRIO.  An Arduino (or equiv) is required to act as a go-between.

One of the most common ways to connect an Arduino to the RoboRIO is via the I2C bus.  This bus uses a 2-wire communication protcol (1 bit each of clock and data) and can send individual or small groups of bytes at a rate of 100Kbps (roughly 10KBps).  This means you can update about 2400 pixels per second, which is too slow for animation using more than about 30 pixels if you have to write each pixel individually.

Driving large numbers of pixels will require the Arduino to be smarter than just a simple repeater of bytes.  It will have to offload some of the computing from the RoboRIO in order to avoid the I2C communication bottleneck.

Two obvious choices that come out of this are:
1. Have the Arduino do all the work and the RoboRIO simply picks from a preset collection of patterns.
1. Have the Arduino provide some acceleration abilities, like step and repeat.  This keeps the main pattern generation on the RoboRIO where it is easier to edit, but reduces the total data sent between the two processors.

# Step and Repeat Protocol
The Step and Repeat Protocol requires the use of data packets sent between the RoboRIO and Arduino.  These packets must have the following characteristics:
* Smaller than 32 bytes per packet in order to meet the WPI I2C library writeBulk restriction.
* A byte sequence that will re-synchronize the byte stream to recover from dropped bytes.

## Packet Structure
There are two layers to a data packet, the container and the payload.  The container simply indicates the size of payload.  The payload can be any legal paint/display command.  The advantage to layering it this way is that any illegal packet can be recognized and rejected with an automatic re-sync on the next valid byte.

### Packet Container
The first byte of the container is the number of bytes in the payload.  This value must be less than the maximum packet size of 16 bytes.  If the payload size is larger than or equal to 16, then the packet receiver is reset and tries again starting with the next byte.  This behavior can be exploited to re-sync by sending a series of 0xff longer than any valid packet (e.g. 16).

### Payload
The payload consists of a series of bytes that specify a paint/display command and data.  Each command is a set length and thus can be validated by the command processor.  Invalid commands (command out of range or payload size mismatch) should be rejected without further processing.

| Command Byte | Data Bytes | Description |
| --- | --- | --- |
| 0x01 | \<empty\> | Display frame on NeoPixels. |
| 0x02 | Pixel address ; RGB value | Set single pixel color at pixel address. |
| 0x03 | Start address ; RGB value ; Length | Set "Length" pixels starting at "Start address". |
| 0x04 | Start address ; RGB value ; Length ; Stride | Set "Length" pixels starting at "Start address", repeat pattern every "Stride" pixels until the end of the strip.<br>Stride of 0 will write the pattern once and stop without repeating. |
| 0x05 | Start address ; RGB value ; Length ; Stride ; Max length | Set "Length" pixels starting at "Start address", repeat pattern every "Stride" pixels until Max length after Start or the end of the strip.<br>Stride of 0 will write the pattern once and stop without repeating.<br>Max Length of 0 will fill to the end of the strip. |

### Example Packets
Here are some example packets.  These can be written from the RoboRIO using writeBulk().

| Description | Packet |
| --- | --- |
| Display the current frame on the NeoPixels | `0x01 0x01` |
| Fill every pixel with medium gray | `0x07 0x04 0x00 0x80 0x80 0x80 0x01 0x01` |
| Fill every third pixel with Red | `0x07 0x04 0x00 0xff 0x00 0x00 0x01 0x03` |
