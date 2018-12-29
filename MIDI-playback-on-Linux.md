Frescobaldi MIDI playback requires:

- The [PortMidi library](http://portmedia.sourceforge.net/portmidi/), which you must install manually only if you are running Frescobaldi from source. Package name depends on Linux distribution: it's called `portmidi` in Fedora and `libportmidi0` in Debian/Ubuntu. If you installed Frescobaldi from a repository, you have it installed already.
- A MIDI synthesizer. The most used software synthesizers in Linux are [TiMidity](http://timidity.sourceforge.net/) and [FluidSynth](http://www.fluidsynth.org/). We recommend the latter, as it's actively developed and can be managed via a GUI tool called [Qsynth](https://qsynth.sourceforge.io/).

Use your package manager to install FluidSynth, Qsynth and some soundfonts to use.
In Fedora you can use the following command:

    sudo dnf install fluidsynth qsynth fluid-soundfont-gm

There are three ways to start the synth (before Frescobaldi):

* Qsynth, a graphical application which you can launch when you need it.
* a systemd service, installed at user level, which will start every time you log in your desktop environment.
* a bash script which will launch fluidsynth and then Frescobaldi.

## Qsynth, FluidSynth GUI

Open Qsynth Setup to edit the basic settings:

- **MIDI** tab: for *MIDI Client Name ID* choose a fixed name (such as qsynth) instead of pid, so Frescobaldi will always have the right port/name set up in the preferences, even if you start Qsynth afterwards.
- **Audio** tab: select the proper audio driver (Pulseaudio, Alsa or Jack). If you use a modern Linux distro, there's a good chance you want to select Pulseaudio.
- **Soundfonts** tab: click on Open to add a Soundfont file, if not listed already.


## systemd FluidSynth service

You may want to start the MIDI synth automatically when you log in your desktop, so you can launch Frescobaldi right away. If your distro is using systemd, you may set up a service file for your user only.

Create the file in your home directory, in this exact location: `~/.config/systemd/user/fluidsynth.service`.
The file should contain these lines:

```
[Unit]
Description=FluidSynth launched in server mode
After=sound.target

[Service]
ExecStart=/usr/bin/fluidsynth -a pulseaudio -m alsa_seq -i -l -s -p FluidSynth /usr/share/soundfonts/default.sf2

[Install]
WantedBy=default.target
```

This command will start fluidsynth as a server process, using pulseaudio as audio driver and a port named FluidSynth.
You may have to adapt above command to your system.

Start the service and see if it works correctly:

    systemctl --user start fluidsynth.service

Then enable the service to let it start at login:

    systemctl --user enable fluidsynth.service

You can then stop it or disable it at any time with the following commands:

    systemctl --user stop fluidsynth.service
    systemctl --user disable fluidsynth.service


## Bash script

The systemd service is convenient but it will run fluidsynth every time you log in your computer and it will keep it running and consuming some resources even if you are not using Frescobaldi.
The best solution would be launching fluidsynth only when you start Frescobaldi and then close it. This can be achieved easily with a simple shell script. Create a file called `frescobaldi`, make it executable and place it in a directory which has higher priority in your PATH environment (e.g. `~/.local/bin/frescobaldi`). Here's an example running Frescobaldi from source code:

```
#!/usr/bin/env bash
/usr/bin/fluidsynth -a pulseaudio -m alsa_seq -i -l -s -p FluidSynth /usr/share/soundfonts/default.sf2 && python3 /path/to/frescobaldi
```
