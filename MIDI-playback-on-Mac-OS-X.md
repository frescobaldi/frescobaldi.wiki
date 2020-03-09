[[English](MIDI-playback-on-Mac-OS-X), [français](Playback-MIDI-sous-Mac-OS-X), [italiano](Riproduzione-MIDI-in-Mac-OS-X)]


Frescobaldi will play MIDI files, but only by sending the output to a synthesizer.
If you don’t have a hardware synthesizer, you’ll need a software synthesizer.

The simplest solution is to download and install [SimpleSynth](http://notahat.com/simplesynth/) (despite the warning on the web page, it works perfectly on all versions of Mac OS X; a 64-bit build for macOS 10.15 Catalina is [available](https://github.com/notahat/simplesynth/issues/4#issuecomment-571359975) as well).

A more advanced solution is based on [FluidSynth](http://www.fluidsynth.org).
It can be installed on Mac OS X via the [MacPorts](https://www.macports.org/) package manager (if you use Homebrew see below).

1. Install FluidSynth by entering `sudo port install fluidsynth` in the Terminal.
2. Install [Qsynth](https://qsynth.sourceforge.io), a GUI for FluidSynth, by entering `sudo port install qsynth` in the Terminal (the application is installed in `/Applications/MacPorts`).
3. Open Qsynth, click on “Setup...” and set the following options:
   * “MIDI” tab: set “MIDI Driver” to “coremidi”,
   * “Audio” tab: set “Audio Driver” to “coreaudio”, “Buffer Size” to “256” and “Audio Device” to “default”,
   * “Soundfonts” tab: “Open...” a SoundFont at your choice: e.g., you can install one of the SoundFonts available in MacPorts (`generaluser-soundfont` or `fluid-soundfont`; use `port contents <port name>` to see where the sf2 files are installed) or you can download one of those listed in [this page from MuseScore’s manual](http://musescore.org/en/handbook/soundfonts).

_You can install FluidSynth also via the [Homebrew](http://brew.sh/) package manager (with `brew install fluid-synth`).
However, Qsynth is not available in Homebrew and the latest release for Mac available at [Qsynth](http://sourceforge.net/projects/qsynth) is very outdated (version 0.3.6, while the current Qsynth version is 0.6.1) and 32-bit only (so it does not run in macOS 10.15 Catalina).
If you use Homebrew you can try to [manually build and install Qsynth](https://qsynth.sourceforge.io/qsynth-index.html#Installation) (if you succeed, you might consider contributing a formula for Qsynth to Homebrew) or you can run FluidSynth directly from the command line._

When you want to play a MIDI file from Frescobaldi, you must have SimpleSynth or Qsynth/FluidSynth running and you must select the correct MIDI port in Frescobaldi’s settings.
Usually, the correct port is automatically selected if you launch SimpleSynth or Qsynth/FluidSynth before Frescobaldi.