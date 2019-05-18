# Focusrite Forte linux mixer support

## Status

Mixer matrix and output level/mute are working, but not initialised. This means you'll have to alter the settings before what they say reflects reality. Input controls are not yet implemented.

## Background

The Forte was released at a similar time to the Scarlett Gen 1 devices, and its USB PID falls within the range of those devices. Unless otherwise stated references to 'scarlett' below refer to the Gen 1 devices, not the Gen 2.

Some aspects of the Forte interface, such as display, are definitely beyond the scope of the alsa mixer interface. Most others probably fit along similar lines to the existing Scarlett.

## Investigation method

The Forte Control application was installed on Windows running inside a virtual machine. The Forte was connected to the virtual machine via USB passthrough, and the USB traffic captured with Wireshark on the host OS. Separate captures were performed for startup, and each of various control interactions. 

## Similarities and differences between Scarlett Gen 1 and Forte

Initial inspection of captured USB traffic showed recognisable commands from the existing scarlett_mixer documentation. There was no obvious similarity to the Scarlett Gen 2 commands, which are apparently entirely different.

### Mixer Matrix

The Forte has a 6 in, 4 out mixer matrix with nodes 0x0100 through 0x117. This is smaller than the matrix in the Scarletts supported by the current scarlett_mixer, with slightly different addressing. The mixer multiplexer works identically to the scarlett, although the Forte Control application doesn't expose this.

### Output level settings

Output levels and muting are controlled identically on the Forte and Scarlett.

### Output and Capture multiplexers

These seem not to exist on the Forte. They aren't exposed in the Forte Control application, and it doesn't use the same control codes the Scarlett uses for these during setup.

### Clock source

The Forte doesn't appear to have multiple clock sources to switch between. This makes sense as it has neither the SPDIF nor ADAT interfaces that (some of) the Scarletts have.

### Input selection, gain, pad and other controls

The Forte uses different control codes for the various input controls, and has more things to control than the Scarletts.

## Newly identified control codes

The newly identified control codes all share bRequest 0x03 and wIndex 0x3c, as used by the Scarlett for sync status, peak meters and initiating saving of settings.

Set:
* 0x0004 - 4096 bytes - assumed to be screen data, 64x64 pixels, either indexed or rrrgggbb colour
* 0x0005 - 1 byte - ??? happens twice when connecting, not observed yet otherwise
* 0x0006 - 2 bytes, chan 0,1 and gain 0x00-0x2a? - input preamp gain, seems to have different ranges depending on the input selection. dB increments vary too.
* 0x0007 - 2 bytes, chan 0,1 and input 0-2 - input selection, mic (0), line (1) or instrument (2) - accompanied by a gain change which is beyond alsa mixer capabilities I think
* 0x0008 - 2 bytes, chan 0,1 and state 0,1 - input high pass filter disable/enable
* 0x0009 - 2 bytes, chan 0,1 and state 0,1 - input 48v phantom power disable/enable
* 0x000a - 2 bytes, chan 0,1 and state 0,1 - input phase invert disable/enable
* 0x000b - 2 bytes, chan 0,1 and state 0,1 - input pad disable/enable
* 0x000b - 4 bytes, ??? happens when connecting, paired with 0x000c and same value, in sections doing bus mute and volume
* 0x000c - 4 bytes, ??? see the 4 byte 0x000b above
* 0x0013 - 1 byte, ??? - once while connecting
* 0x00a5 - 8 bytes, ??? - once while connecting

Get:
* 0x0012 - ??? - once while connecting

## Things not investigated yet

* capacitive keys and their backlighting
* rotary encoder
* input cable detection
* external power detection
* display message format
* level setting to dB mapping

In the Windows Forte Control application various things are only available when the external power is applied. In particular the output levels are limited, and 48V power is not available. This sort of logic is probably not achievable with the alsa mixer.