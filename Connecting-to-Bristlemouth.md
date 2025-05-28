BOREALIS connects to a Bristlemouth bus for power and communications. This includes commands which configure how Borealis behaves on powerup, output emitted by Borealis via the Bristlemouth interface as it runs.

## Bristlemouth traffic

### Configuration commands

The following configuration variables are recognized by the Mote firmware:

- `enable_daq_recording`: Boolean flag (0 or 1), defaults to 1. If enabled, the Mote requests that the DAQ start recording immediately after delivering a valid timestamp to the DAQ.

- `enable_dsp`: Boolean flag, defaults to 1. If enabled, the Mote requests that the DAQ microcontroller perform basic DSP and emit any of several possible messages (i.e. PSPL).

- `enable_pgram`: If this is enabled, then in addition to emitting PSPL messages, the DAQ microcontroller will emit finer-resolution PGRAM messages which are suitable for realtime scrolling spectrogram displays, or additional processing.

- `enable_sbc`: Boolean flag, defaults to 0. If enabled, the Linux SBC will be powered up, and the DAQ's USB raw data output to it enabled, once the Mote has delivered a valid timestamp to the DAQ.

- `sbc_command`: A string which will be executed as root on the Linux SBC upon boot, for the purpose of enabling various services desired by the end user. Defaults to `/usr/local/bin/borealis_default.sh`.

- `sample_rate`: Defaults to 31250 samples per second. This value is communicated to the DAQ prior to starting recording or other uses of the ADC data stream. Other possible values of interest include standard sample rates such as 32000, 48000, or 96000 sps, in addition to lower sample rates. Power consumption and recording capacity will vary as expected with sample rate.

These configuration variables can be set via `bm cfg` commands (TODO: document) at the Spotter USB CDC console, or via `cfg sys set` commands at the Mote USB CDC console. The exact syntax of these is described in the Bristlemouth documentation (TODO matt help linkify these).

### Output messages

fill this out

### Other traffic

The Borealis Mote is configured to receive GPS time from the attached Spotter buoy and pass it through to the DAQ microcontroller as standard NMEA messages, so that the DAQ microcontroller can timestamp the data in the logged `.wav` files and in the outgoing USB data stream.

The Borealis Mote also implements part of the functionality of the Bristlemouth `serial_bridge` example, allowing the attached Linux SBC to emit any Bristlemouth traffic it wants to.

## Physical description

There are two Bristlemouth ports on the pressure vessel. By default, if only one device is on the Bristlemouth bus, it should be connected to port A. Nominal Bristlemouth power is 24v. The unused ports should be covered by blanking plugs to prevent electrolysis and short circuiting of the power bus.
![image](https://github.com/user-attachments/assets/f21d9cfb-1c8f-4d98-abf4-290470b1bf61)

If using with the Sofar Smart Mooring system, the system should be placed with the hydrophone facing up unless the user has a specific reason to mount upside down. In the event of flooding, the compressed air may protect the microSD card from being completely saturated with seawater. 
![image](https://github.com/user-attachments/assets/132db100-6eb2-435d-91d0-f7e0a73a82fd)

