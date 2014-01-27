Written by Philippe Massart

***
**WARNING: this installation guide is currently deprecated in favor of the new installation method based (almost) only on MacPorts.**

Please use the new installation instructions: [English](How-to-install-Frescobaldi-on-Mac-OS-X), [français](Comment-installer-Frescobaldi-sous-Mac-OS-X), [italiano](Come-installare-Frescobaldi-in-Mac-OS-X).
***

Here is a step by step guide to installing Frescobaldi on a Mac OS X system.
Frescobaldi has some known issues on a mac (see below) but after these steps
you should be able to:
- use Frescobaldi (of course)
- launch Frescobaldi with a double clickable icon
- play MIDI

### Installing Frescobaldi and dependencies

Install macports ( http://www.macports.org ).
Using the Terminal, run these 2 commands to update macport :

```
sudo port -v selfupdate
sudo port -v upgrade outdated
```

Once done, it's time to install the dependencies of frescobaldi 
(depending on your computer, it may last some hours):

```
sudo port -v install py27-pyqt4
sudo port install poppler +quartz +qt4
```

PyQt makes a link between python and qt4, but we need a library (Python-Poppler-Qt) to link
them with poppler to have the PDF preview. (Frescobali's author developed
Python-Poppler-Qt.) You have to download it here: 
https://python-poppler-qt4.googlecode.com/files/python-poppler-qt4-0.16.3.tar.gz


Double click to unzip. In the Terminal you have to go to the folder where
it was unzipped (for instance cd Downloads/python-poppler-qt4-0.16.3 ).

Run these 2 commands. The first one will compile the library, the second
one will install it. The second one needs admin access (password will be
asked after the sudo... command).

```
python setup.py build
sudo python setup.py install
```

If you have some problems with these 2 steps, it can be necessary to specify
the complete python path:

```
/opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin/python2.7 setup.py build
sudo /opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin/python2.7 setup.py install
```

Download Frescobaldi (see http://www.frescobaldi.org/) then move the tarball/archive file (named something like "frescobaldi-2.0.10.tar.gz") to your Applications folder and expand it there.  (Note that you do _not_ need to install Frescobaldi as described in the documentation included with the download.)  

The path to the frescobaldi binary would then be something like: /Applications/frescobaldi/frescobaldi 
(where the first "frescobaldi" is the folder name, and the second one is the binary itself).  

### Telling Frescobaldi where to find LilyPond

* Open Frescobaldi and go to Preferences > LilyPond Preferences
* Under "LilyPond versions to use" click "Add" and under "LilyPond Command" enter the following path:
<code>/Applications/LilyPond.app/Contents/Resources/bin/lilypond</code> 
* If "LilyPond.app" is not located under "Applications" on your system, change this path accordingly.

### Creating a launcher

* download the software Platypus (  http://sveinbjorn.org/software ) and launch it
* choose a name in  App Name field 
* choose "Shell" in the popup "Script type"
* choose "None"  in the popup "Output"
* click "New" and paste these lines (change it according to your user name and frescobaldi folder name):

```
#!/bin/sh 

cd /Applications/frescobaldi 
/opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin/python2.7 frescobaldi
```

_make sure the frescobaldi path above matches the folder name in '/Applications/'. It may be postfixed with the version number is you use the auto Mac unzip_

* show "Advanced options" and uncheck all boxes on the right, except "Runs in background"
* you may choose a custom icon (by drag and drop)
* click "Create"

### MIDI output

Frescobaldi uses an external synthesizer that must be launched for Frescobaldi to use it.
That synthesizer uses a soundfont. If you don't have a soundfont, you may use the one included
in Musescore. (  http://musescore.org/  )

* in the Terminal, install portmidi and fluidsynth :
```
sudo port -v install portmidi
sudo port -v install fluidsynth
```

* download qsynth, a mac graphical interface for fluidsynth (  http://sourceforge.net/projects/qsynth )
* launch qsynth, click on "setup"
* MIDI tab; choose "CoreMidi" in the "Midi driver" popup
* Audio tab; choose "Coreaudio" in the "Audio driver" popup
* under the same tab, set "buffer size" to 256 and choose "Default" for "Audio device"
* soundfonts tab, choose a soundfont (the one included in Musescore or any other).
* validate; in Frescobaldi go to Preferences, then MIDI settings, click refresh MIDI ports, then choose the fluidsynth virtual port that should appear as a new option

### Upgrading to a new version of Frescobaldi

Upgrading is much simpler than installing Frescobaldi for the first time. Just download Frescobaldi, move the tarball/archive into your Applications folder, and expand it there.  

If you make the folder name the same as the previous installation (rename the previous one first) then your existing launcher should still work with the new version of Frescobaldi.  Or you could make a new launcher for the new version, and keep using the previous launcher for the previous version.

I hope to have some time to make this easier to read (and, why not, include it to Frescobaldi website)

Philippe 