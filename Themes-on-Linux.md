# Themes and Styling (Linux, non-Qt Desktops)

Frescobaldi's appearance can be changed in several way, including selecting a global style in the Preference menu. There are a number of issues to understand here, which are explained on this page. *(Note: As of the time of writing (Dec 2019) I don't have a full understanding of the issue of theming, so it may be incomplete or even incorrect)*

The first thing to understand is that Frescobaldi is written using the Qt framework of the [Qt Project](https://en.wikipedia.org/wiki/Qt_Project), which is also responsible for the visual appearance of every aspect of the application. This means that -- while Frescobaldi runs without problems on non-Qt-based desktops (like e.g. Gnome or Cinnamon) the visual style is independent of the desktop's theming engine.

## About Styling

Styles are set in `Edit=>Preferences=>General Preferences`, and initially the list of available styles may include only a few entries:

* Default
* Windows
* Fusion

which is present on a freshly installed GNOME desktop.

`Default` refers to the global desktop settings (but more on that below), which typically is a reference to one of the other available entries.

## Additional Themes

Linux distributions typically include a package `qt5-style-plugins` which provides a number of additional GUI styles to choose from.

**NOTE:** There is a style `gtk2` that is known to crash Frescobaldi on many or all platforms, preventing it from restarting. If you are hit by this issue you have to manually edit Frescobaldi's configuration file `$HOME/.config/frescobaldi/frescobaldi.conf`, search for the entry `guistyle=gtk2`, and change the value to e.g. `cleanlooks` to make Frescobaldi start again.

Two more themes are available through the `adwaita-qt` package that implements a *copy* of GTK3's default theme (in a regular and a dark variant). Note that these are native Qt themes that *mimick* the appearance of the GTK3 themes, they do not *use* the models.

## Desktop Integration

To be continued