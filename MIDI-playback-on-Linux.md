## Synthesizers

Install one of the following synthesizers using your preferred package manager:

- [FluidSynth](http://www.fluidsynth.org/)
- [TiMidity](http://timidity.sourceforge.net/)

You'll need also the soundfonts (in Fedora you can install the package `fluid-soundfont-gm`).
The synth should be run before Frescobaldi.

Example of TiMidity run via the ALSA sequencer interface:

    timidity -iA

Example of FluidSynth run in server mode:

    fluidsynth -a pulseaudio -m alsa_seq -i -l -s -p FluidSynth /usr/share/soundfonts/default.sf2

## Autostart synth

You may want to avoid the command line and start the MIDI synth automatically when you log in. There are at least two options.

### Desktop autostart

Add a .desktop file to `~/.config/autostart`.
Here's an example of `~/.config/autostart/fluidsynth.desktop` (adjust the Exec value to your needs):

```
[Desktop Entry]
Comment=FluidSynth MIDI Synthesizer
Exec=fluidsynth -a pulseaudio -m alsa_seq -i -l -s -p FluidSynth -R 0 -C 0 -c 2 -z 512 -r 48000 /usr/share/soundfonts/default.sf2
GenericName=MIDI Synth
Icon=system-run
Name=FluidSynth
StartupNotify=true
Terminal=false
Type=Application
```

### Systemd service

If your distro is using systemd, you may set up a service file for your user only. This will work **only if you don't have PulseAudio installed** (see [this explanation](http://lists.linuxaudio.org/pipermail/linux-audio-user/2014-October/099439.html)).

Create the file in the proper location:

    mkdir -p ~/.config/systemd/user
    touch ~/.config/systemd/user/timidity.service

Now edit that file with your favorite editor and add these lines:

```
[Unit]
Description=TiMidity++ Daemon
After=sound.target

[Service]
ExecStart=/usr/bin/timidity -iA

[Install]
WantedBy=default.target
```

Start the service and see if it works correctly:

    systemctl --user start timidity.service

Then enable the service to let it start at login:

    systemctl --user enable timidity.service
