Frescobaldi updated the underlying frameworks when switching from version 2 to 3, therefore installation from source has changed as well. This page gives a detailed report of what should be necessary to install Frescobaldi 3 to run from its Git repository on Linux.  
*(Last update: January 2018)*

*Note:* “Running from Git” refers to running both the *Frescobaldi* application and the *python-ly* core module from the code in their Github repositories. There are a number of dependencies that can still be installed in different ways, which will be described in detail below.

These instructions are known to work on the following Linux distributions (the choice of desktop should be irrelevant):

| Distribution | Version    | Desktop  | Comments |
---------------|------------|----------|----------|
| Ubuntu       | 16.04      | Mate     | This was the base for initially writing this page, but it is not clear (from recollection) whether the SIP incompatibility section at the bottom of the page is (still?) applicable. Anyway, the python3-poppler-qt packages on Ubuntu are known to not be completely reliable yet. |
| Ubuntu       | 17.10      | Mate     | Should work as described by installing the packages with APT and the two repositories through Git |
| Debian       | 9/Stretch  | Cinnamon | Should work as described by installing the packages with APT and the two repositories through Git |
| Debian       | 10/Buster  | LxQt | Should work as described by installing the packages with APT and the two repositories through Git |

Please let us know about successes or problems on these and other systems as well.

## Dependencies

Frescobaldi requires several packages/modules to be present on the machine, which can be installed in several ways: through the distribution's package manager, from PyPi, or directly from source. Below are instructions for all variants.

*Note:* If your distribution's package repository contains a `frescobaldi` package `>= 3.0` you should be able to install all dependencies at once by installing this package. These will be available for Frescobaldi run from its Git repository too.

### Python3

Python3 should be available on any current Linux distribution. If it isn't already installed by default the package `python3` can be installed through the distribution's package manager.

Frescobaldi requires Python3 `>= 3.4`

### PyQt5

PyQt5 is the application infrastructure Frescobaldi is built upon, and it has to be installed through the distribution's package manager. The following packages are required:

* python3-pyqt5 
* python3-pyqt5.qtsvg
* python3-pyqt5.qtwebkit

The PyQt version has to be compiled against the installed version of Python, but when using the distribution packages this should never be an issue.

It is possible to install PyQt5 manually by compiling from source, but this is out of scope for this document.

Frescobaldi requires PyQt5 `>= TO-BE-ADDED!`

### Poppler

Generated scores are displayed using the Poppler library with a custom Python binding, which has to be installed too. In many distributions this is available as the package `python3-poppler-qt5` and can be installed as such.

However, in some distributions it may not be available, and it has been reported that some distributions provide incompatible versions (the package has to be compiled exactly against the installed version of PyQt). If you can't find the package or if you experience any errors that resemble those described in [this issue report](https://github.com/wbsoft/frescobaldi/issues/838) please refer to the section for manually rebuilding this package [at the end of this document](#user-content-workaround-building-python-poppler-qt5-from-source).


## Getting the Main Code

Running Frescobaldi from source requires two repositories to be downloaded, [Frescobaldi](https://github.com/wbsoft/frescobaldi) and [python-ly](https://github.com/wbsoft/python-ly). The latter can also be installed through the distribution package `python3-ly` or pip, but when "running from source" anyway it is preferable to use the repository directly.

Download both repository to directories of your choice. This can be done by downloading the source package from the [Frescobaldi](https://github.com/wbsoft/frescobaldi/releases) and [python-ly](https://github.com/wbsoft/python-ly/releases) release pages. However, it is preferable to clone the repositories directly with Git (if it is installed). Assuming a base directory `~/git/frescobaldi`

```
cd ~/git/frescobaldi
git clone https://github.com/wbsoft/frescobaldi
git clone https://github.com/wbsoft/python-ly
```

will download everything needed.

## “Installing” Frescobaldi

Running Frescobaldi from source essentially means invoking Python3, pointing it to the Frescobaldi entry file and providing the right Python environment for it. We strongly recommend to *first* make that work from the command line and *then* integrate it into your desktop's menu mechanism.

### Command Line Invocation

#### python-ly

The Python interpreter running Frescobaldi has to know where to find the `python-ly` module. If this has been installed as a distribution package or through pip you don't have to take care of that yourself. To check if this is the case you can call `python3` in a terminal and enter `import ly` at the Python prompt. If this doesn't trigger an error you are good to go (type `exit()` to leave the Python shell).

However, if you want to use `python-ly` directly from its Git repository (which we assume you want when you read this page) you have to explicitly tell Python3 where it can find `python-ly`

**TO BE CONTINUED after https://github.com/wbsoft/frescobaldi/pull/1049 has been handled.**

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


## Workaround: Building python-poppler-qt5 From Source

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