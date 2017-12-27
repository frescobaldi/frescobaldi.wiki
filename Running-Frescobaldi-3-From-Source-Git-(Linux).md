Frescobaldi updated the underlying frameworks when switching from version 2 to 3, therefore installation from source has changed as well. This page gives a detailed report of what should be necessary to install Frescobaldi 3 to run from its Git repository on Linux. Last update: September 2017

Compatibility matrix (choice of desktop should be less critical than distribution and version):

| Distribution | Version    | Desktop  | Comments |
---------------|------------|----------|----------|
| Ubuntu       | 16.04      | Mate     | This was the base for initially writing this page, but it is not clear (from recollection) whether the SIP incompatibility section at the bottom of the page is (still?) applicable. Anyway, the python3-poppler-qt packages on Ubuntu are known to not be completely reliable yet. |
| Ubuntu       | 17.10      | Mate     | Should work as described by installing the packages with APT and the two repositories through Git |
| Debian       | 9/Stretch  | Cinnamon | Should work as described by installing the packages with APT and the two repositories through Git |
| Debian       | 10/Buster  | LxQt | Should work as described by installing the packages with APT and the two repositories through Git |

Please let us know about successes or problems on these and other systems as well.

## Prerequisites: Python, PyQt, Poppler

Frescobaldi 3 runs on Python3 and PyQt 5 exclusively, so these are the fundamental requirements.

Python 3 should be available on any current Linux distribution so this is not explained here. However, PyQt is not regularly installed nowadays. PDF scores are displayed using the Poppler library with a custom Python binding.

The following command (as root or with `sudo` should install the dependencies:

```bash
apt install git python3-pyqt5 python3-pyqt5.qtsvg python3-poppler-qt5 python3-pyqt5.qtwebkit
```

to get the basics going. (The latter is necessary because in PyQt5 the SVG module is not included in the core packages.

However, depending on the distribution there may be an incompatibility between Poppler and the packages it binds to. So if you experience any errors that resemble those described in [this issue report](https://github.com/wbsoft/frescobaldi/issues/838) please refer to the section for manually rebuilding this package at the end of this document.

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
package manager). However, the most popular desktop environments (such as GNOME, KDE, LxQT and others) follow the [Freedesktop spec](https://standards.freedesktop.org/desktop-entry-spec/desktop-entry-spec-latest.html), a standard which defines a `.desktop` file which works the same in all of them.

**Note**: *As the desktop file will not read the PYTHONPATH environment variable defined in `.bashrc`, the easiest solution is installing python-ly through the package manager (it should be called `python3-ly` in most distributions); or pip (`sudo pip3 install python-ly`), in case you need the latest version.*

Pay attention to replace all the uppercase words in below paths with your real paths.
First copy `frescobaldi.desktop` file from source directory to the correct path:

    cp /PATH/TO/frescobaldi/frescobaldi.desktop ~/.local/share/applications/

Then edit the Exec key in `~/.local/share/applications/frescobaldi.desktop`:

    Exec=python3 /home/USER/FOLDER/frescobaldi/frescobaldi

The path must be absolute and without any reserved character, such as `~`.

Finally copy the icon file from source directory to the correct path:

    cp /PATH/TO/frescobaldi/frescobaldi_app/icons/frescobaldi.svg ~/.local/share/icons/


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