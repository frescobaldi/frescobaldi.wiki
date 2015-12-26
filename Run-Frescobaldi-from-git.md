As Frescobaldi is written in Python (an [interpreted programming language](https://en.wikipedia.org/wiki/Interpreted_language)), you don't need to compile and install it in order to run it. You can just run it from source. This can be useful not only for developers but also for users, who can easily update to a new version or checkout a specific branch to test a new upcoming feature.

Install the system dependencies listed in [INSTALL](https://github.com/wbsoft/frescobaldi/blob/master/INSTALL). Git is optional: you can use the Github web interface or install git and work on the command line.

You must get the sources of both [python-ly](https://github.com/wbsoft/python-ly) and Frescobaldi, either by donwloading the zip archive through the Github interface or using `git clone`:

    git clone git@github.com:wbsoft/python-ly.git
    git clone git@github.com:wbsoft/frescobaldi.git

Then you must let your system know the paths to these sources. In Linux and Mac you should add these lines in your `~/.bashrc` (replace `/path/to/` with the actual path you chose):

    export PYTHONPATH=/path/to/python-ly
    export PATH=/path/to/frescobaldi:$PATH

Now you can start Frescobaldi from the command line by typing `frescobaldi`.

Finally, you may want to add this application to the system menu. In Linux desktop environments which follow the Freedesktop standard this can be achieved by copying the desktop file to a proper location, e.g.:

    cp /path/to/frescobaldi/frescobaldi.desktop ~/.local/share/applications/

When you want to upgrade you enter frescobaldi source directory and pull the latest changes:

    cd /path/to/frescobaldi
    git pull

If Frescobaldi refuses to launch after this and complains about the `python-ly` version you
have to update that as well:

    cd /path/to/python-ly
    git pull

If you want to test a new feature, you must checkout the relevant branch, e.g.:

    cd /path/to/frescobaldi
    git branch -a
    git checkout manuscript-viewer

Alternatively you can open the `Git` menu in Frescobaldi (which is only available if you
run it from the Git repository). This lists all branches that are available locally, and
you can select one to restart Frescobaldi from that branch.

If you are a translator, you can see the changes made after running these commands:

    cd frescobaldi_app/po
    make
