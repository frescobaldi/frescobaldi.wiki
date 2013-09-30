*[Contributor's Guide Home](https://github.com/wbsoft/frescobaldi/wiki/Contributor%27s-Guide)*

This guide shows the *very first* things to do when adding
a dockable panel to Frescobaldi.
For any additional options please look at the code of the
existing dockable panels in Frescobaldi.
This document may simply ease your initial way into the code.

Dockable panels are those tools that are listed in the
lower part of the `Tools` menu.
Creating a dockable panel is useful for adding a user
interface for something that should be constantly available.

A dockable panel resides in its own module, so the first
thing to do is create a new subdirectory,
say `new_panel`.
The first item of this subdirectory is the `__init__.py`
or module file.
It may be a good idea to start with a copy of an existing
dockable panel module file, e.g. `miditool/__init__.py`

The essential part in this file is one class that is
subclassing `panel.Panel`.
There are a few basic things to do:

* Create the class and instantiate it as part of the `mainwindow`
* Set a key sequence that isn't in use already
* fill in the `translateUI` method
* copy the `createWidget` method literally.
  This method will be called automatically by Frescobaldi
  when the panel is actually requested for the first time.

```python
class NewPanel(panel.Panel):
    def __init__(self, mainwindow):
        super(NewPanel, self).__init__(mainwindow)
        self.hide()
        self.toggleViewAction().setShortcut(QKeySequence("Meta+Alt+N"))
        mainwindow.addDockWidget(Qt.LeftDockWidgetArea, self)

    def translateUI(self):
        self.setWindowTitle(_("A New Dockable Panel"))
        self.toggleViewAction().setText(_("&New Dockable Panel"))
        
    def createWidget(self):
        from . import widget
        w = widget.Widget(self)
        return w
```
You can copy this snippet literally and simply replace the strings
and the class name with custom values.

---

Now add a file `widget.py` in the same folder.
This contains the main content of our panel.

In this file you will have one class with a definition like the following:

```python
class Widget(QWidget):
    def __init__(self, tool):
        super(Widget, self).__init__(tool)
        # Add layout elements

        self.translateUI()

    def translateUI(self):
        # ...
```

Inside these files you can implement the whole functionality for
your new dockable panel.
Of course you can add more classes if you should need to.
Some exisiting panels also use widgets that have been defined in the `widgets` directory.

---

To integrate the new panel in the Frescobaldi interface you have to
open `panelmanager.py`, find the section where all panels are loaded
and add a line

```python
self.loadPanel("new_panel.NewPanel")
```

That's all there is to creating a dockable panel interface.