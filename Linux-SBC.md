Borealis ships with a Raspberry Pi Zero 2W as an optional backseat coprocessor, which, when powered up, receives the raw acoustic data stream via a USB connection from the SCARI DAQ, for fanout to any number of soft-realtime DSP processes, and optional logging. The [cobs_to_shm](https://github.com/appliedoceansciences/cobs_to_shm) repository implements the Linux end of the interface between the DAQ microcontroller and soft-realtime logging and processing environment on the Linux SBC, as well as some simple examples of how to interact with the resulting sample data, both in realtime and in postprocessing.

### Details

A simple consistent overhead byte stuffing (COBS) framing scheme is used to turn the byte-oriented link (a USB CDC serial device, although the software will work as-is on a physical serial port of sufficient baud rate) into a packet-oriented link, allowing discrete acoustic and nonacoustic data packets to be interleaved and sent via the same pipe.

This COBS framing is removed by the receiver code on the Linux SBC, and each resulting packet has a logging header prepended and, if necessary, some padding bytes appended, and these are written to disk in ten-second chunks (without gaps). The filename of each completed ten-second-chunk file is written to `stdout` when each file is finished, allowing downstream logic to do something with each file (such as compress it and move it to a more permanent location, or simply delete it as in the below example).
 
Simultaneously, the packets are fanned out to any other interested soft-realtime DSP processes via a ring buffer in shared memory. These reader processes can each come and go or misbehave in various ways without any possibility of interrupting other reader processes or the logging to disk, as long as they do not starve the entire SBC of processing power or memory.

Example soft-realtime reader code is available natively for C and Python, which reads packets from the zero-copy shared memory ring buffer. Processing in other languages is possible (at the expense of the zero-copy property) by using a stub reader process (in C or Python) which simply yields the stream of packets via its stdout, suitable for piping into a downstream or parent process implemented in another language.

## Instructions

### Connecting to the Pi

Upon powerup, the Linux SBC is configured to attempt to connect to a Wi-Fi network with the ssid `borealis`, password `borealis`. The default username and password is, likewise, `borealis`/`borealis`. 

### Flashing a new card

Detailed instructions on how to reproduce the default Borealis Linux SBC environment can be found in the documentation for the [borealis_sbc](https://github.com/appliedoceansciences/borealis/wiki/Linux-SBC) repository.