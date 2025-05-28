BOREALIS is the Bristlemouth Open Recorder & Edge-processor for Acoustic Low-power Information Systems (BOREALIS), a cutting-edge solution for passive acoustic monitoring and edge processing. Designed by Applied Ocean Sciences, BOREALIS delivers unmatched versatility, energy efficiency, and seamless Bristlemouth ecosystem integration.

### Functional description

BOREALIS consists of a Sensor Tech SQ17 hydrophone, low-power fully-differential preamp, delta-sigma analog-to-digital converter (ADC), data acquisition microcontroller (DAQ) with microSD card slot, Bristlemouth Mote for configuration and connectivity with the Bristlemouth bus and ecosystem, and Raspberry Pi Zero 2W for soft-realtime coprocessor functionality as desired by the customer.

TODO: move all of this detail to appropriate sections

The acoustic DAQ is the heart of BOREALIS. A Sensor Tech SQ17 hydrophone is located under a guard to protect the sensor element. The guard consists of four aluminum spacers, a 316 stainless steel circular plate, and a resin printed cover to minimize flow noise. The guard may be removed if desired by user (See guard maintenance).

The hydrophone is connected to a preamp with 26.44 dB of gain. The output of the preamp drives a 24-bit delta-sigma ADC, which in low power mode has an effective SNR of 108 dB. In order to reduce power consumption and improve SD card lifetime, these samples are dithered by adding a triangular PDF dither function prior to truncation to 16 bits of precision. This is a well-established audio technique that whitens the quantisation noise, allowing subsequent FFT-based processing or other coherent averaging to recover the extra few bits of resolution, and see tones that would otherwise be below the quantization noise floor.

Data is stored on the DAQ microSD card as signed 16-bit little endian PCM `.wav` files, and can also be made available in near-real-time on the attached Linux single-board computer (SBC). See Linux SBC portion of the repo. Note: historical data stored on the acoustic DAQ microSD card cannot be retrieved by the Linux SBC. Recovery of data recorded to the microSD card on the acoustic DAQ is only possible by opening of the enclosure. Data stored on the Linux SBC may be exfiltrated via the SBC's Wi-Fi connection.
