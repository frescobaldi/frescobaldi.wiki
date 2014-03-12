# Basic installation

[Homebrew](http://brew.sh) is the easiest way to install Frescobaldi on Mac OS X: once you've installed Homebrew, you can simply type `brew install frescobaldi` and a working installation of Frescobaldi and Lilypond will be created without any further intervention from you.

However, in my opinion, it's better to download your own copy of LilyPond.app from http://www.lilypond.org/macos-x.html , then install Frescobaldi according to the following instructions:

* `brew install frescobaldi --without-lilypond` (this will prevent another copy of Lilypond from being installed)
* from within Frescobaldi, go to Frescobaldi | Preferences… | LilyPond Preferences, click "Add…", and supply the path to your LilyPond command (this will be something like /Applications/LilyPond.app/Contents/Resources/bin/lilypond ).

# Getting the latest version

The Homebrew maintainers do a great job, but of course they're only human, and may not immediately incorporate updates into the master repository. If you want to make absolutely sure that you've got the latest version of the Frescobaldi formula, please use my tap at https://github.com/marnen/homebrew-extras. (For more about taps, see [Homebrew's documentation](/Homebrew/homebrew/wiki/brew-tap).)

If you want to do this, then *before* you install Frescobaldi, type `brew tap marnen/extras`. This will let Homebrew know about my tap (you'll only ever have to do this once).

When you do this, you may see a message like
```
Warning: Could not tap marnen/extras/frescobaldi over Homebrew/homebrew/frescobaldi
```

If you see that, it means that the official repository has a conflicting (likely older) version of the formula, so to get the new version, you'll need to do `brew install marnen/extras/frescobaldi`. If you don't see a message like that, then `brew install frescobaldi` will get you the version from my repository.

# After installation

By default, the Homebrew installer generates Frescobaldi.app, which is a native Mac .app wrapper for the Frescobaldi program (you can do `brew install frescobaldi --without-launcher` if you don't want this). At the end of the Homebrew installation process, you'll see a couple of commands that you can copy and paste in order to link the application into your ~/Applications or /Applications directory.

# MIDI

Frescobaldi will play MIDI files, but only by sending the output to a synthesizer. If you don't have a hardware synthesizer to hook up, you'll need a software synthesizer. I recommend [SimpleSynth](http://notahat.com/simplesynth/): it's a native Mac .app, requires no additional dependencies, and (despite the warning on the Web page) works perfectly on Mountain Lion.

# Problems?

Please contact me or (better) post to the [Frescobaldi Google group](https://groups.google.com/forum/#!forum/frescobaldi). Basic [Homebrew troubleshooting](https://github.com/Homebrew/homebrew/wiki/Troubleshooting) may also be helpful.

—Marnen Laibow-Koser, marnen at marnen dot org