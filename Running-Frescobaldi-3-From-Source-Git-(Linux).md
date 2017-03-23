Frescobaldi updated the underlying frameworks when switching from version 2 to 3, therefore installation from source has changed as well. This page gives a detailed report of what was necessary to install Frescobaldi 3 on a clean installation of Ubuntu MATE 16.04. Time of writing is October 2016.

## Python and PyQt

Frescobaldi 3 runs on Python3 and PyQt 5 exclusively, so these are the fundamental requirements.

Python 3 should be available on any current Linux distribution so this is not explained here. However, PyQt is not regularly installed nowadays. The following steps are required:

```bash
sudo apt-get install git
sudo apt-get install python3-pyqt5
sudo apt-get install python3-pyqt5.qtsvg
```

to get the basics going. (The latter is necessary because in PyQt5 the SVG module is not included in the core packages.

## Poppler for the PDF Viewer

PDF scores are displayed using the Poppler library and a custom binding. In general this *should* be installable with

```
sudo apt-get install python3-poppler-qt5
```

However, currently there is an incompatibility between this and the packages it binds to. So if you experience any errors that resemble those described in [this issue report](https://github.com/wbsoft/frescobaldi/issues/838) please refer to the section for manual rebuilding this package at the end of this document.

## Getting the Repositories

For running Frescobaldi from source you need both the program itself and the `python-ly` library. So in a directory of your choice (e.g. `~/git/frescobaldi`) clone both with

```
cd ~/git/frescobaldi
git clone https://github.com/wbsoft/frescobaldi
git clone https://github.com/wbsoft/python-ly
```
## “Installing” Frescobaldi

### Command Line Invocation

In order to make the python-ly library known to Frescobaldi (Python) you have to add it to the Python path. For command line usage it is sufficient to append 

```
export PYTHONPATH=/path/to/python-ly:$PYTHONPATH
```
to the file `~/.bashrc`. (In order to immediately use it without restarting the terminal you can write `source ~/.bashrc`)

Now it should be possible to invoke Frescobaldi from the command line with

```
python3 ~/git/frescobaldi/frescobaldi/frescobaldi
```
(the first "frescobaldi" is our (arbitrary) root directory, then there is the repository itself, and finally
the entry script).

In order to simplify the invocation you can create a wrapper script somewhere in your search path (in many distributions the place to look for is `~/bin`. If not please consult your distro's reference or community). A file `~/bin/frescobaldi` should have the content

```
#!/bin/bash
PYTHONPATH=$PYTHONPATH:/path/to/python-ly python3 /path/to/frescobaldi/frescobaldi $@
```

(If this is used for starting Frescobaldi it's not necessary to separately add python-ly to $PYTHONPATH.)

Once this file is executable (run `chmod u+x frescobaldi` in the bin directory) typing
`frescobaldi` from any working directory should launch Frescobaldi.

### Menu or Desktop Starter

Different Linux distributions and particularly Desktop Environments have different ways of creating
desktop shortcuts or menu entries for custom programs (i.e. programs not installed through the native
package manager). So details are not explained here.

However, the file `~/.bashrc` is usually *only* evaluated when starting a terminal, so the environment
variables set there are not applicable to desktop menus. The consequence of this is that `python-ly` is
not added to Python's search path. In order to deal with this issue you can investigate which configuration script your Desktop Environment reads upon login. Or you can write the Frescobaldi wrapper script as shown above and simply invoke that from a desktop shortcut.

## Fix the SIP incompatibility

If you experience strange internal errors that prevent using Frescobaldi you may be affected by [this problem](https://github.com/wbsoft/frescobaldi/issues/838). In this case you will currently have to rebuild the Poppler bindings, which is a more involved process:

I have found the following packages to be required for building the Poppler bindings locally:

```
sudo apt-get install build-essential python3-distutils-extra python3-sip-dev libpoppler-qt5-dev pyqt5-dev qt5-default
```
which in turn install quite a few secondary dependencies. However, once that is finished you should be able to obtain, build and install the module with

```
cd ~/git
git clone https://github.com/wbsoft/python-poppler-qt5
cd python-poppler-qt5
python3 setup.py build
sudo python3 setup.py install
```

After that Frescobaldi should be running properly on Ubuntu 16.04