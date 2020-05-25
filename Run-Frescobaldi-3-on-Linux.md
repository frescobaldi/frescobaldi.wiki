## Installing “From Source”

If the `frescobaldi` package of version 3 is *not* included in a distribution Frescobaldi can be “installed from source” as described below. This is a painless process if all directions are followed carefully (especially regarding versions), and actually all Linux users are encouraged to do so. It will allow them to use the latest features and to easily test new features, helping the developers improve the program.

“Installing from source” refers to

* installing dependencies from the distribution packages,
* running both the *Frescobaldi* application and the *python-ly* core module from the code in their Github repositories, and
* building and installing *qpageview*.

There is (usually) no compilation involved, except for *qpageview*.

The instructions are known to work on the following Linux distributions. Please help us by letting us know about successes or problems on these and especially other systems.

| Distribution | Version    |
---------------|------------|
| Ubuntu       | 16.04 (- 17.04, not tested) |
| Ubuntu       | 17.10      |
| Ubuntu       | 18.04      |
| Debian       | 9/Stretch  |
| Debian       | 10/Buster  |
| Debian       | 11/bullseye (10 Testing) |
| Mint         | 18.3       |
| Mint         | 19.1/19.2  |


## Step-by-step Instructions

The following sequence has worked on a number of computers with pristine installations of Ubuntu 17.10, Debian 9/10 and Linux Mint 18.3 (= Ubuntu 16.04). A base directory `$HOME/git/frescobaldi` is assumed. For distributions that don't use `apt` you have to adapt the commands, and it can't be guaranteed that the packages have the same names.

More in-depth explanations follow below, also covering the topic of desktop integration.

```
# make sure everything is up-to-date
sudo apt update && sudo apt upgrade

# install dependency OS packages
sudo apt install python3-pyqt5 python3-pyqt5.qtsvg python3-pyqt5.qtwebengine python3-poppler-qt5 git

# clone repositories (application and our own depencencies)
mkdir -p ~/git/frescobaldi # if it doesn't exist
cd ~/git/frescobaldi
git clone https://github.com/frescobaldi/frescobaldi
git clone https://github.com/frescobaldi/python-ly
git clone https://github.com/frescobaldi/qpageview

# install local dependencies as editable packages
pip install -e ./qpageview
pip install -e ./python-ly

# create link to starter
# this assumes you have `~/bin` in your `$PATH`, otherwise adapt to your system
cd ~/bin
ln -s ~/git/frescobaldi/frescobaldi/frescobaldi
# (first "frescobaldi" is our base directory, 
#  second the Frescobaldi Git repository,
#  third the actual starter script)

# check invocation through command line (from any working directory)
frescobaldi

```

## Dependencies

Frescobaldi requires several packages/modules to be present on the machine, which can be installed in several ways: through the distribution's package manager, from PyPi, or directly from source. However, we **strongly recommend using the distribution's package manager** for installing the dependencies, and only this approach is described here.

*Note:* If your distribution's package repository contains a `frescobaldi` package `>= 3.0` you can install this and have all the dependencies set up. With that in place you can skip the following sections and still run Frescobaldi from source (in parallel).

### PyQt5

PyQt5 is the application infrastructure Frescobaldi is built upon, and it has to be installed through the distribution's package manager. The following packages are required:

* python3-pyqt5
* python3-pyqt5.qtsvg
* python3-pyqt5.qtwebengine

On Debian based distributions:  
`sudo apt install python3-pyqt5 python3-pyqt5.qtsvg python3-pyqt5.qtwebengine`

Frescobaldi requires PyQt >= 5.4, but all distributions listed above work properly.

### Poppler

Generated scores are displayed using the Poppler library with a custom Python binding, which has to be installed too. In the distributions listed above this is available as the package `python3-poppler-qt5` and can be installed as such.

On Debian-based distributions:  
`sudo apt install python3-poppler-qt5`

Or, in a single step together with the other packages:  
`sudo apt install python3-pyqt5 python3-pyqt5.qtsvg python3-pyqt5.qtwebkit python3-poppler-qt5`


However, there have been reports about problems with this package in some distributions. If you can't find the package or if you experience any errors that resemble those described in [this issue report](https://github.com/wbsoft/frescobaldi/issues/838) please refer to the section for manually rebuilding this package [at the end of this document](#user-content-workaround-building-python-poppler-qt5-from-source).

### qpageview

qpageview has been a part of Frescobaldi until version 3.1.2, but has now been made a project of its own and thus needs to be installed separately.  If you were already running Frescobaldi from source before, you need to either remove the previous installation and reinstall everything as described above, or remove the qpageview folder, which if you followed the instructions above is found at `~/git/frescobaldi/frescobaldi/frescobaldi_app/qpageview`.


## The Main Code Repositories

Running Frescobaldi “from source” means that both the [Frescobaldi](https://github.com/wbsoft/frescobaldi) and the [python-ly](https://github.com/wbsoft/python-ly) packages have to be used from their source repositories. *`python-ly` may or may not be present or even installed as the `python3-ly` package on your system but it is advisable to use _both_ from their actual code repositories in order to avoid version conflicts.*

On the Github project pages links are provided to download the repositories as ZIP files, but it is *strongly* recommended not to do that but to *clone* them using Git. This will not only give you the easiest way to keep the repositories up-to-date and to easily test new features - actually it is even simpler than downloading and extracting an archive.

Example for cloning with Git through HTTPS (for this guide we assume a common base directory `$HOME/git/frescobaldi`.):

```
sudo apt install git # or the corresponding command on other distributions
mkdir -p ~/git/frescobaldi
cd ~/git/frescobaldi
git clone https://github.com/wbsoft/frescobaldi.git frescobaldi
git clone https://github.com/wbsoft/python-ly.git python-ly
git clone https://github.com/wbsoft/qpgeview.git qpageview
```


## Running Frescobaldi

Now that all necessary packages are in place we can start Frescobaldi. There is no installation process necessary, just the right invocation. Running Frescobaldi from source essentially involves

* invoking Python with `python3`
* pointing to the entry file `~/git/frescobaldi/frescobaldi`
* pointing to `python-ly` by preceding the command line with  `PYTHONPATH=~/git/python-ly:$PYTHONPATH`

So the line

`PYTHONPATH=~/git/python-ly:$PYTHONPATH python3 ~/git/frescobaldi/frescobaldi`

should start up Frescobaldi.

**TO BE UPDATED after https://github.com/wbsoft/frescobaldi/pull/1049 has been handled.**  
This pull request will allow pointing to python-ly using a command line option, which seems cleaner than adding to $PYTHONPATH.

### Using a wrapper script

Instead of manually typing this complex command line every time you should create a wrapper script. This will also be necessary for the integration in a desktop menu later on.

```
#!/bin/bash
PYTHONPATH=~/git/python-ly:$PYTHONPATH python3 ~/git/frescobaldi/frescobaldi $@
```

Place this content in a file `~/bin/frescobaldi` (if `~/bin` is in your (distribution/desktop specific) `$PATH`) and make it executable with `chmod +x ~/bin/frescobaldi`. Now Frescobaldi can be started by simply running `frescobaldi` from the command line. **TODO:** *Where are the command line options documented?*

### Menu or Desktop Starter

Different Linux distributions and particularly Desktop Environments have different ways of creating
desktop shortcuts or menu entries for custom programs (i.e. programs not installed through the native
package manager). However, the most popular desktop environments (such as GNOME, KDE, LxQT and others) follow the [Freedesktop spec](https://standards.freedesktop.org/desktop-entry-spec/desktop-entry-spec-latest.html), a standard which defines a `.desktop` file which works the same in all of them.

Frescobaldi provides both a `.desktop` file and an icon that can be used to integrate the program in a desktop's applications menu with only a little modification.

First copy `frescobaldi.desktop` file from source directory to the correct path:

    cp ~/git/frescobaldi/frescobaldi.desktop ~/.local/share/applications/

Then edit the `Exec` key in `~/.local/share/applications/frescobaldi.desktop`:

    Exec=/home/USER/bin/frescobaldi

Please replace `USER` with your actual username. The path must be absolute and without any reserved character such as `~`.

Finally copy the icon file from source directory to the correct path:

    cp ~/git/frescobaldi/frescobaldi_app/icons/frescobaldi.svg ~/.local/share/icons/

Now Frescobaldi should be present in your applications menu in a range of categories (which you can edit in the `.desktop` file if you want). Note that it may be necessary to log out and in again of your desktop session for this change to take effect.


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
