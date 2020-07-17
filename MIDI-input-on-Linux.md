MIDI input allows to enter notes conveniently by using a MIDI instrument (usually a keyboard).

## ALSA setup

This guide has been tested on a MIDI keyboard connected via USB. It was automatically recognized, as soon as plugged in, without having to install anything.\
In order to hear the sound produced by the keyboard, you have to connect it to a synthesizer. This guide assumes you've already read [[MIDI playback on Linux|MIDI-playback-on-Linux]] and set up a synthesizer. We'll use `aconnect` (ALSA sequencer connection manager) to see all the audio input and output devices, find their IDs and connect them. When we first run it, we see:

```
$ aconnect -l
client 0: 'System' [type=kernel]
    0 'Timer           '
    1 'Announce        '
client 14: 'Midi Through' [type=kernel]
    0 'Midi Through Port-0'
client 20: 'LPK25' [type=kernel,card=1]
    0 'LPK25 MIDI 1    '
client 129: 'FLUID Synth (qsynth)' [type=user,pid=8877]
    0 'Synth input port (qsynth:0)'
```

LPK25 is the name of the keyboard and its ID is `20:0`. The synthesizer is FLUID Synth, identified by `129:0`. So we can connect them using this command:

    aconnect 20:0 129:0

Now playing the keyboard will produce sounds.

Clear the connection and the playback will stop:

    aconnect -x

More information on [Ted's Linux MIDI Guide](http://tedfelix.com/linux/linux-midi.html).

## Frescobaldi setup

Frescobaldi does not detect automatically the available MIDI input devices. You have to set it up in the Preferences, under *MIDI Settings»MIDI Ports»Input port*.

## Usage

TODO: work in progress
