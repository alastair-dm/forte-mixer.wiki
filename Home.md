# Focusrite Forte linux mixer support

## Background

The Forte was released at a similar time to the Scarlett Gen 1 devices, and its USB PID falls within the range of those devices.

Some aspects of the Forte interface, such as display, are definitely beyond the scope of the alsa mixer interface. Most others probably fit along similar lines to the existing Scarlett.

## Investigation method

The Forte Control application was installed on Windows running inside a virtual machine. The Forte was connected to the virtual machine via USB passthrough, and the USB traffic captured with Wireshark on the host OS. Separate captures were performed for startup, and each of various control interactions. 

## Similarities and differences between Scarlett Gen 1 and Forte

Initial inspection of captured USB traffic showed recognisable commands from the existing scarlett_mixer documentation. 

### Mixer Matrix

The Forte has a 6 in, 4 out mixer matrix with nodes 0x0100 through 0x117. This is smaller than the matrix in the Scarletts supported by the current scarlett_mixer, with slightly different addressing. The mixer multiplexer works identically to the scarlett, although the Forte Control application doesn't expose this.

### Output level settings

Output levels and muting are controlled identically on the Forte.

### Output and Capture multiplexers

These seem not to exist on the Forte. They aren't exposed in the Forte Control application, and it doesn't use the same control codes the Scarlett uses for these during setup.

### Clock source

The Forte doesn't appear to have multiple clock sources to switch between. This makes sense as it has neither the SPDIF nor ADAT interfaces that (some of) the Scarletts have.

### Input selection, gain, pad and other controls

The Forte uses different control codes for the various input controls, and has more things to control than the Scarletts.

## Things not investigated yet

* capacitive keys and their backlighting
* rotary encoder
* input cable detection
* external power detection
* display message format
* level setting to dB mapping

In the Windows Forte Control application various things are only available when the external power is applied. In particular the output levels are limited, and 48V power is not available. This sort of logic is probably not achievable with the alsa mixer.