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

#### PSPL

These messages encode the RMS sound pressure level (SPL) in decidecade bands. During each integration interval of length `dt` (nominally 0.98304 seconds), the mean-squared SPL is calculated for each decidecade band, with a weighting that accounts for alignment with the underlying FFT as in [1]. The set of reported decidecade bands will be those which fully fit within the flat portion of the passband, and have sufficient support within the underlying FFT, as noted in [1].

The rms SPLs are each encoded with 12 bits, representing the half-open interval from -192 dB to 0 dB relative to ADC full scale, in 0.046875 dB increments. After extracting the given unsigned 12-bit integer and applying these offset and scaling values, the final conversion to absolute rms SPL levels in dB re uPa² requires adding the level in dB re uPa² of a full-scale signal at the ADC. This offset, or scaling factor if applied in SI units after converting from dB, will be a simple property of the hydrophone and the analog signal path (primarily preamp gain) between it and the ADC.

Conversion of these values from mean-squared SPL in uPa², to SEL in uPa² seconds, may be performed downstream by multiplying the mean-squared SPL by `dt`. Note that these conversions must be applied in SI units prior to final conversion to dB.

[1] ISO 7605:2023 section 1.1.4.3, Calculation of band levels in frequency domain using the DFT

#### PGRAM

These messages encode pixel values, or equivalently, power per band, in a format that can be rendered into a near-real-time scrolling spectrogram by downstream utilities, or plotted as line plots of band power versus time, from messages that are individually small enough to fit in an SBD packet.

The set of frequency bins is logarithmically spaced, switching to linear spacing below a limit determined uniquely by the values of `df` and `bands_per_octave`. Specifically, the first of the log-spaced output bins would be the Nth linearly spaced frequency bin from DC, counting from zero, where `N = ceil(bands_per_octave / log(2))`. By convention, the lowest two linear frequency bins (the DC bin and the one adjacent to it) are omitted, as they are dominanted by whatever residual DC component is present, such that there are `N - 2` linearly-spaced bins in each message, and the first of the log-spaced bins is centered at a frequency of `N * df`. Python functions are available which map back and forth between frequency and bin index, given `df` and `bands_per_octave`.

The value of `df` depends on the ADC sample rate and the FFT length. As currently implemented, the FFT length is not configurable, as most use cases would prefer a value at least as large as the available SRAM permits, and fixing it at compile time allows for a longer FFT length within the available SRAM.

The log-frequency bins are populated with weighted averages over a sliding window of the original linear Hann-windowed FFT bins, with width and normalization calculated such that properties of interest are continuous across the lin-log boundary. The frequency of a high-SNR tone in either region can be correctly inferred to sub-bin precision, and renormalizing the spectrogram to show noise spectral density in power per Hz works as expected.

The levels within each band are quantized to 0.75 dB increments and encoded with the half-open interval from 0 to 256 representing the half-open interval from -192 to 0 dB relative to full scale at the ADC. That is, a full-scale sine wave should result in a level of -3.01 dB, and be encoded with a bin value of 252. This range is sufficient to encode the quietest and loudest expected levels assuming the analog stage supports 22 effective bits, followed by a reasonable-length FFT.

The independent parameter `dt`, assuming it is longer than `0.5 / df`, indicates how many FFT frames were incoherently averaged together to produce each output message. This value can be dialed from milliseconds to hours as desired.


### Other traffic

The Borealis Mote is configured to receive GPS time from the attached Spotter buoy and pass it through to the DAQ microcontroller as standard NMEA messages, so that the DAQ microcontroller can timestamp the data in the logged `.wav` files and in the outgoing USB data stream.

The Borealis Mote also implements part of the functionality of the Bristlemouth `serial_bridge` example, allowing the attached Linux SBC to emit any Bristlemouth traffic it wants to.

## Physical description

There are two Bristlemouth ports on the pressure vessel. By default, if only one device is on the Bristlemouth bus, it should be connected to port A. Nominal Bristlemouth power is 24v. The unused ports should be covered by blanking plugs to prevent electrolysis and short circuiting of the power bus.
![image](https://github.com/user-attachments/assets/f21d9cfb-1c8f-4d98-abf4-290470b1bf61)

If using with the Sofar Smart Mooring system, the system should be placed with the hydrophone facing up unless the user has a specific reason to mount upside down. In the event of flooding, the compressed air may protect the microSD card from being completely saturated with seawater. 
![image](https://github.com/user-attachments/assets/132db100-6eb2-435d-91d0-f7e0a73a82fd)

