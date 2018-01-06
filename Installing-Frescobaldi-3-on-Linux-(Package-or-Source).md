Frescobaldi 3 switched its underlying infrastructure from Python 2 to Python 3 and from PyQt4 to PyQt5, so installing it after Frescobaldi 2 basically means installing everything from scratch. This page gives detailed instructions on how to run Frescobaldi either from the distribution packages or “from source”.  
*(Last update: January 2018)*

## Installing From Distribution Packages

If Frescobaldi 3 is included in the distribution's packages it can be obtained by simply installing the package `frescobaldi` using the distribution's package manager. This is known to be the case for

* Ubuntu 17.10 artful (3.0.0)
* Debian 9 stretch / 10 buster / sid (3.0.0)

If this is possible it is of course the easiest way to use Frescobaldi.
If the `frescobaldi` package is *not* included in your distribution (or still in version 2) - or if you want to have and test the latest features - you can install Frescobaldi “from source” as described below.

## Installing “From Source”

“Installing from source” refers to running both the *Frescobaldi* application and the *python-ly* core module from the code in their Github repositories. In general this is *necessary* if Frescobaldi 3 is not available as a distribution package. The dependencies have to be installed through the distribution's package manager while the two core packages are manually set up.

**NOTE:** There have been discussions about Frescobaldi 3 not working on different distributions. The issue has not been fully resolved yet, but it seems that the dependencies **should be installed through the distribution packages** and not through Pip or the `setup.py` included with Frescobaldi. The main issue is that all components have to be in exactly compatible versions.

These instructions are known to work on the following Linux distributions (the choice of desktop should actually be irrelevant):

| Distribution | Version    | Desktop  | Comments |
---------------|------------|----------|----------|
| Ubuntu       | 16.04      | Mate     | Should work as described. The “SIP incompatibility workaround” at the bottom of this page has originally been written for this version, but it seems it is no longer applicable. |
| Ubuntu       | 17.10      | Mate     | Should work as described |
| Debian       | 9/Stretch  | Cinnamon | Should work as described |
| Debian       | 10/Buster  | LxQt     | Should work as described by  |
| Mint         | 18.3       | Cinnamon | Should work as described |

Please let us know about successes or problems on these and other systems as well. Especially there are no clear reports about any distributions *not* based on Ubuntu or Debian yet.

The following explanations are rather verbose to explain some of the pitfalls. Towards the [bottom of this page](https://github.com/wbsoft/frescobaldi/wiki/Installing-Frescobaldi-3-on-Linux-%28Package-or-Source%29/_edit#step-by-step-instructions) there is a condensed set of instructions that has worked on a number of computers and that can be tried out (before or after reading the explanations).

## Dependencies

Frescobaldi requires several packages/modules to be present on the machine, which can be installed in several ways: through the distribution's package manager, from PyPi, or directly from source. As mentioned above we strongly recommend using the distribution's package manager, therefore only this approach is described here.

*Note:* If your distribution's package repository contains a `frescobaldi` package `>= 3.0` you should be able to install all dependencies at once by installing this package. These will be available for Frescobaldi to run from its Git repository too.

### PyQt5

PyQt5 is the application infrastructure Frescobaldi is built upon, and it has to be installed through the distribution's package manager. The following packages are required:

* python3-pyqt5 
* python3-pyqt5.qtsvg
* python3-pyqt5.qtwebkit

On Debian based distributions:  
`sudo apt install python3-pyqt5 python3-pyqt5.qtsvg python3-pyqt5.qtwebkit`

Frescobaldi requires PyQt >= 5.4, but all distributions listed above work properly.

### Poppler

Generated scores are displayed using the Poppler library with a custom Python binding, which has to be installed too. In the distributions listed above this is available as the package `python3-poppler-qt5` and can be installed as such.

On Debian-based distributions:  
`sudo apt install python3-poppler-qt5`

Or, in one step with the other packages:  
`sudo apt install python3-pyqt5 python3-pyqt5.qtsvg python3-pyqt5.qtwebkit python3-popller-qt5`

However, in some distributions it may not be available, and it has been reported that some distributions provide incompatible versions (the package has to be compiled exactly against the installed version of PyQt). If you can't find the package or if you experience any errors that resemble those described in [this issue report](https://github.com/wbsoft/frescobaldi/issues/838) please refer to the section for manually rebuilding this package [at the end of this document](#user-content-workaround-building-python-poppler-qt5-from-source).


## The Main Code Repositories

When running Frescobaldi “from source” both the [Frescobaldi](https://github.com/wbsoft/frescobaldi) and the [python-ly](https://github.com/wbsoft/python-ly) packages have to be used from their source repositories. python-ly may or may not be present or even installed as the `python3-ly` package on your system but it is advisable to use *both* from their actual code repositories in order to avoid version conflicts.

On the Github project pages the repositories provide links to download as ZIP file or to clone with Git, using both SSH and HTTPS addresses. Save/clone both repositories anywhere to your disk, for this guide we assume a common base directory `$HOME/git`.

Example for cloning with Git through HTTPS:

```
cd ~/git
git clone https://github.com/wbsoft/frescobaldi.git frescobaldi
git clone https://github.com/wbsoft/python-ly.git python-ly
```

will download everything needed.

## Running Frescobaldi

Running Frescobaldi from source essentially involves

* invoking Python3
* pointing it to the Frescobaldi entry file
* providing the right Python environment for it. 

We strongly recommend to *first* make that work from the command line and *then* integrate it into your desktop's menu mechanism.

### Command Line Invocation

The invocation of Frescobaldi includes three parts:

* Pointing to `python-ly` by preceding the command line with  
  `PYTHONPATH=~/git/python-ly:$PYTHONPATH`  
  (assuming the example paths given above)
* invoking Python with  
  `python3`
* pointing to the entry file  
  `~/git/frescobaldi/frescobaldi`

So the line

`PYTHONPATH=~/git/python-ly:$PYTHONPATH python3 ~/git/frescobaldi/frescobaldi`

should start up Frescobaldi.

**TO BE UPDATED after https://github.com/wbsoft/frescobaldi/pull/1049 has been handled.**  
This pull request will allow pointing to python-ly using a command line option, which seems cleaner than adding to $PYTHONPATH.

#### Using a wrapper script

**2018-01-06: Continue here**

#### Permanently adding python-ly to the Python path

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

## Step-by-step Instructions

The following sequence has worked on a number of computers with pristine installations of Ubuntu 17.10, Debian 9/10 and Linux Mint 18.3 (= Ubuntu 16.04). a base directory `$HOME/git` is assumed.

```
# make sure everything is up-to-date
sudo apt update && sudo apt upgrade 

# install dependencies
sudo apt install python3-pyqt5 python3-pyqt5.qtsvg python3-pyqt5.qtwebkit python3-popller-qt5 git

TO-BE-CONTINUED here:

# clone repositories

# create wrapper script
# (make sure it is executable and in the search path)

# copy desktop starter files

# check invocation through command line and desktop menu

```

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