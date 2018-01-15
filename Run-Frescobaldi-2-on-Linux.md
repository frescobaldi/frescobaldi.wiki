Manual installation of Frescobaldi 2 is only recommended if for some reason Frescobaldi 3 does *not* run on a given distribution. From the Debian line of distributions this is only known for Debian <= 8 (oldstable), Ubuntu < 16.04, Mint < 18, so it should be a rare case. Even on these distributions it should be possible to install Frescobaldi 3 by manually compiling a dependency package.

The following is a short list of commands that should install Frescobaldi 2 below a directory `$HOME/git`. For further explanations and desktop integration please refer to the [Frescobaldi 3 guide](Run-Frescobaldi-3-on-Linux).

Frescobaldi 2 runs with Python 2 or Python 3, depending on the availability of dependencies in a given distribution. To determine the options run the following commands:

```
# python2 dependencies
apt-cache policy python-qt4 python-poppler-qt4

# python3 dependencies
apt-cache policy python3-pyqt4 python3-poppler-qt4

```

If any of these complains about a package that can't be found the option is ruled out on your distribution. If you have chosen a Python version for your installation please only use the appropriate commands from the following listing


```
# make sure everything is up-to-date
sudo apt update && sudo apt upgrade

# install *either* of the following sets of dependencies
# python2
sudo apt install python-qt4 python-poppler-qt4
# python3
sudo apt install python3-pyqt4 python3-poppler-qt4

# clone repositories
mkdir ~/git
cd ~/git
git clone https://github.com/wbsoft/frescobaldi
git clone https://github.com/wbsoft/python-ly

# checkout major release 3
cd frescobaldi
git checkout v2.x

# create wrapper script
# (make sure ~/bin exists and is in the search path (or adapt))
#
# python2 version
echo "#!/bin/bash" > ~/bin/frescobaldi
echo "PYTHONPATH=~/git/python-ly:$PYTHONPATH python ~/git/frescobaldi/frescobaldi $@" >> ~/bin/frescobaldi
#
# python3 version
echo "#!/bin/bash" > ~/bin/frescobaldi
echo "PYTHONPATH=~/git/python-ly:$PYTHONPATH python3 ~/git/frescobaldi/frescobaldi $@" >> ~/bin/frescobaldi

# make wrapper script executable
chmod +x ~/bin/frescobaldi

# check invocation through command line (from any working directory)
frescobaldi

```
