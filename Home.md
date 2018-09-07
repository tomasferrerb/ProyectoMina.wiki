

### Proyecto Controlador de Paneles LED Industriales P10 


Introduction

UART (Universal Asynchronous Receiver/Transmitter) is a serial communication protocol in which data is transferred serially i.e. bit by bit. Asynchronous serial communication is widely used for byte oriented transmission. In Asynchronous serial communication, a byte of data is transferred at a time.

UART serial communication protocol uses a defined frame structure for their data bytes. Frame structure in Asynchronous communication consists:

START bit: It is a bit with which indicates that serial communication has started and it is always low.
Data bits packet: Data bits can be packets of 5 to 9 bits. Normally we use 8-bit data packet, which is always sent after the START bit.
STOP bit: This usually is one or two bits in length. It is sent after data bits packet to indicate the end of frame. Stop bit is always logic high.
UART Frame Structure

Usually, an asynchronous serial communication frame consists of a START bit (1 bit) followed by a data byte (8 bits) and then a STOP bit (1 bit), which forms a 10-bit frame as shown in the figure above. The frame can also consist of 2 STOP bits instead of a single bit, and there can also be a PARITY bit after the STOP bit.

Raspberry Pi UART

Raspberry Pi has two in-built UART which are as follows:

PL011 UART
mini UART
PL011 UART is an ARM based UART. This UART has better throughput than mini UART.

In Raspberry Pi 3, mini UART is used for Linux console output whereas PL011 is connected to the On-board Bluetooth module.

And in the other versions of Raspberry Pi, PL011 is used for Linux console output.

Mini UART uses the frequency which is linked to the core frequency of GPU. So as the GPU core frequency changes, the frequency of UART will also change which in turn will change the baud rate for UART. This makes the mini UART unstable which may lead to data loss or corruption. To make mini UART stable, fix the core frequency. mini UART doesn’t have parity support.

The PL011 is a stable and high performance UART. For better and effective communication use PL011 UART instead of mini UART.

It is recommended to enable the UART of Raspberry Pi for serial communication. Otherwise, we are not able to communicate serially as UART ports are used for Linux console output and Bluetooth module.

Raspberry Pi 3 UART Pins

Raspberry Pi UART Pins

Raspberry Pi 3 UART Pins

Configure UART on Raspberry Pi

In Raspberry Pi, enter following command in Terminal window to enable UART,

sudo raspi-config
Select -> Interfacing Options

Raspi config - Interface Option

 

After selecting Interfacing option, select Serial option to enable UART

Raspi config - Serial Interface

 

Then it will ask for login shell to be accessible over Serial, select No shown as follows.



 

At the end, it will ask for enabling Hardware Serial port, select Yes,



 

Finally, our UART is enabled for Serial Communication on RX and TX pin of Raspberry Pi 3.



 

Then, reboot the Raspberry Pi.