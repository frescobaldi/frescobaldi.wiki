The easiest way to run Frescobaldi 3 on Windows is to use the installer from the [Releases page](https://github.com/wbsoft/frescobaldi/releases). However, it may be useful to run Frescobaldi directly from its Git repository in order to test the latest unreleased features or to use a custom version started from an alternative Git branch.

This basically works by using a pre-built installation and replacing the actual Python code with that from the repository, which should work as long as the custom version doesn't rely on any Python modules that are not included in the binary release. (see the [Updating](#updating-the-binary-part-of-the-installation) section at the bottom of this page).

The process is described in the last section of [README-development](https://github.com/wbsoft/frescobaldi/blob/master/README-development) and should work as described. At least I could verify it on Windows 7 with using all the default options the various installers presented me.

1. install a recent version of Frescobaldi, using the Frescobaldi.Setup.exe installer from the [Releases page](https://github.com/wbsoft/frescobaldi/releases).
2. install Git Bash for Windows from http://msysgit.github.com/ (using the default options or change them
   if you know what you're doing)
3. open up the Git Bash command prompt (the installer may do that for you)  
   you will now be in your usual home directory
4. make a directory where the Fresocbaldi Git repository will be located:  
   `mkdir dev`  
   `cd dev`
5. download the frescobaldi source code from GitHub:  
   `git clone https://github.com/wbsoft/frescobaldi.git`  
   (this will create the directory `frescobaldi` *within* `dev`
6. Copy all files and directories except the `frescobaldi_app` directory from the *installed* Frescobaldi
   into the Git repository. This can be done using the Windows Exporer or in the Git bash:

```bash
cd frescobaldi   
cp /c/Program\ Files\ \(x86\)/Frescobaldi/*.pyd .
cp /c/Program\ Files\ \(x86\)/Frescobaldi/frescobaldi.exe .
cp /c/Program\ Files\ \(x86\)/Frescobaldi/*.dll .
cp /c/Program\ Files\ \(x86\)/Frescobaldi/python35.zip .
cp /c/Program\ Files\ \(x86\)/Frescobaldi/iconengines .
cp /c/Program\ Files\ \(x86\)/Frescobaldi/imageformats .
cp /c/Program\ Files\ \(x86\)/Frescobaldi/platforms .
cp /c/Program\ Files\ \(x86\)/Frescobaldi/printsupport .
```
(replace `/c/Program\ Files\ \(x86\)/Frescobaldi` with the actual path chosen during installation.)

7. Optionally checkout the Git branch you want to run Frescobaldi on:  
   `git checkout my-custom-branch`
8. Now start `frescobaldi.exe` from the Git repository rather than the one installed (so you'll probably want to make sure not to use the Program Menu shortcuts created during installation).


### Updating the Binary Part of the Installation

Updating Frescobaldi is generally done by simply issueing `git pull` on the command line, just like during installation. Using `git checkout <branch-name>` it is possible to test specific feature branches. However, as noted in the introduction there is a certain limitation: as soon as the code in the Git repository tries to `import` a Python module that had not been required at the time the binary release had been created Frescobaldi will fail with a message similar to that reported in https://github.com/wbsoft/frescobaldi/issues/1108. Depending on how it is used this may prevent the start of the application as a whole or it may trigger an exception message when the specific new functionality is requested. The only way to deal with this situation is to update the binary part of the Frescobaldi installation, either by waiting for a new release or by building such a Windows installation locally.

**TODO:** Investigate the procedures to locally create a new build and document them here.

---

*Note:* This guide is intended to explain *running* Frescobaldi from the Git repository, it does not give further advice on *developing*, i.e. how to commit and create pull requests etc.