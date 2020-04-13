[[English](How-to-install-Frescobaldi-on-Mac-OS-X), [français](Comment-installer-Frescobaldi-sous-Mac-OS-X), [italiano](Come-installare-Frescobaldi-in-Mac-OS-X)]

These instructions explain how to install Frescobaldi on Mac OS X using [MacPorts](https://www.macports.org/) or [Homebrew](https://brew.sh/).
Starting with version 2.17.1, prebuilt application bundles are also provided in the [Releases page](https://github.com/wbsoft/frescobaldi/releases).

**WARNING!**
_Due to a packaging problem in the current release, the prebuilt application bundle does not include the Documentation Browser and the SVG View.
The application bundle currently available in Homebrew is version 3.1.1, which is broken; as soon as it is updated to 3.1.2 it will be the same as our prebuilt application bundle (being it a cask, see [below](#homebrew)), with the same limitation.
The MacPorts version is fully functional.
See [#1244](https://github.com/frescobaldi/frescobaldi/issues/1244) for more details._


# Prerequisites

Install either [MacPorts](https://www.macports.org/) or [Homebrew](https://brew.sh/), if you don’t already have one of them on your system.
Beware that you should not install _both_ on the same system, unless you know very well what you are doing.

_At the moment, due to the warning above, you may prefer MacPorts._

You should also install [LilyPond](https://lilypond.org/), the music engraving program that is used by Frescobaldi to typeset the music you enter.
You may install it with the package manager of your choice or by downloading the application bundle directly from the website.


# MacPorts

To install Frescobaldi, open the Terminal and enter `sudo port install frescobaldi`.

After the installation, to run Frescobaldi open the application bundle installed in `/Applications/MacPorts` or enter `frescobaldi` in the Terminal.

To set up MIDI playback, see [MIDI playback on Mac OS X](MIDI-playback-on-Mac-OS-X).

To upgrade or uninstall Frescobaldi, follow MacPorts’ instructions:
[upgrade](https://trac.macports.org/wiki/UsingMacPortsQuickStart#Upgradingexistingports),
[uninstall Frescobaldi](https://guide.macports.org/#using.port.uninstall)
(see also [Finding Leaves](https://guide.macports.org/#using.common-tasks.findleaves)),
[uninstall MacPorts](https://guide.macports.org/#installing.macports.uninstalling).

MacPorts provides also `frescobaldi-devel`, which may sometimes be ahead of the latest released version.


# Homebrew

Since version 2.20.0, Frescobaldi is available in Homebrew as a cask.
This means that they distribute the same prebuilt application bundle that we provide in the [Releases page](https://github.com/wbsoft/frescobaldi/releases).

_For this reason, Homebrew installations are affected by the same bug present in our prebuilt application, as mentioned in the warning above.
If you use Homebrew you can try to [write a formula](https://docs.brew.sh/Adding-Software-to-Homebrew) for Frescobaldi 3, which would solve that issue; you may base your work on [the formula for Frescobaldi 2](https://github.com/marnen/homebrew-extras/blob/master/frescobaldi.rb) written by [Marnen Laibow-Koser](https://github.com/marnen), which provided Frescobaldi in Homebrew up to version 2.19.0._

To install Frescobaldi, open the Terminal and enter `brew cask install frescobaldi`.

After the installation, you will find the application bundle in `/Applications`.

To set up MIDI playback, see [MIDI playback on Mac OS X](MIDI-playback-on-Mac-OS-X).

To upgrade or uninstall Frescobaldi, follow Homebrew’s instructions:
[upgrade](https://docs.brew.sh/FAQ#how-do-i-update-my-local-packages),
[uninstall Frescobaldi](https://docs.brew.sh/FAQ#how-do-i-uninstall-a-formula),
[uninstall Homebrew](https://docs.brew.sh/FAQ#how-do-i-uninstall-a-formula).


# Solving problems

If you have any problems installing Frescobaldi on Mac OS X, you can open an issue [here on GitHub](https://github.com/wbsoft/frescobaldi/issues/new) or post to [Frescobaldi’s mailing list](https://groups.google.com/forum/#!forum/frescobaldi).

You should also read the documentation for your package manager, in particular [Homebrew’s troubleshooting page](https://docs.brew.sh/Troubleshooting) or [MacPorts’ FAQ](https://trac.macports.org/wiki/FAQ).


## Known problems

### MacPorts: <username> is not in the sudoers file

If you try to use the `sudo` command while logged in under a non-admin account, you’ll get the message
```
<username> is not in the sudoers file.  This incident will be reported.
```

To fix this you can either log in to an admin account through Mac OS X, or you can access an admin account right in the Terminal by entering:
```
su <admin-username>
```

and entering the admin account password.
Then when you use the `sudo` command enter your admin account password again.
