# Winlink TNC and modems

## History

The history with data over radio goes many years back in 
the 1980s. 

### The TNC
The TNC was a box that took the keystrokes from the 
terminal serial line, RS232, and put then into X25 type packets, 
the amateurs used an adapted standard AX25. This put the string 
of bytes (characters typed) into a packet's payload. Hence the name
packet radio. 

### Packet switched 

A packet-switched network breaks data into small, self-contained
chunks called packets (each with a header for routing info and a
payload of data) and sends them across shared links to their
destination. Instead of locking up one dedicated line for the entire
transfer, routers and switches forward packets independently—often
taking different paths—and the receiving device reassembles them.

Sending data in packets is an old idea, of which X25 is the one that
the telecom sector embraced and developed. Another is the ubiquitous IP
used on the internet. For more on a 
[packed switched net](https://en.wikipedia.org/wiki/Packet_switching).


### The modem
The [modem](https://en.wikipedia.org/wiki/Modem) translate 
the serial bits ones and zeroes into 1200 Hz and 2200 Hz tones. 
In standard 1200 baud AX.25 packet radio (Bell 202 AFSK), 
1200 Hz is the Mark (1) and 2200 Hz is the Space (0). 
Actually it detect flanks rather than the frequency itself.

These frequencies were the modulation send over the radio. 
The speed was 1200 (Baud) (bits/second). About 120 characters 
per second. 
More than enough for a pure text bulletin board. 

At 9600 Baud the modulation is very different and 
the bits/sec do not necessary correspond to the Baud rate. 
[Baud is symbols per second](https://en.wikipedia.org/wiki/Baud) 
and a symbol can be 1 or more bits.

![Old packet radio](8packetstation.gif)

This old setup still live today, but all signal handling 
are taken over by software. 


## Modern - Only software

Figures about how the Terminal Node Controller and
the Modems work together and the data flow. Some 
manually drawn, but most by Gemini.

CAT control done on dedicated control lines and
libraries.

An overview of Winlink client Pat propagating
through the TNC, modem and soundcard to the 
transceiver:
![TNC and modem overview](TNC-Softmodem.jpg)

More details how data and control uses ports to
control the TNC and how the modem works with the 
sound card:
![TNC and modem details](TNC-Softmodem-details.jpg)

Some more detailed information how the different 
units handle and move data. Also how the data is converted
from a bit stream to packets through modulation and
finally to audio frequencies to the transceiver:
![TNC and modem info](TNC-Softmodem-info.jpg)

The data flow illustrated in another way:
![TNC and modem flow](TNC-Softmodem-flow.jpg)


