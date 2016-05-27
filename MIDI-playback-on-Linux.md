## TiMidity

Install [TiMidity](http://timidity.sourceforge.net/) using your preferred package manager.
In order to make it available to Frescobaldi, run first TiMidity via the ALSA sequencer interface (option `-iA`):

    timidity -iA

Then launch Frescobaldi.

You may want to avoid the command line and start timidity automatically when you log in. If your distro is using systemd, you may set up a service file for your user only.  Create the file in the proper location:

    mkdir -p ~/.config/systemd/user
    touch ~/.config/systemd/user/timidity.service

Now edit that file with your favorite editor and add these lines:

```
[Unit]
Description=TiMidity++ Daemon
After=sound.target

[Service]
ExecStart=/usr/bin/timidity -iA

[Install]
WantedBy=default.target
```

Start the service and see if it works correctly:

    systemctl --user start timidity.service

Then enable the service to let it start at login:

    systemctl --user enable timidity.service
