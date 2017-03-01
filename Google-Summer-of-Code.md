**Frescobaldi** has been accepted as a mentoring organization for [Google Summer of Code](https://summerofcode.withgoogle.com/) 2017 (GSoC). If you are a full-time student you may now apply to work on a Frescobaldi project between March 20 and April 3, but we strongly recommend to get in touch with us before, by posting on our [users' mailing list](https://groups.google.com/forum/#!forum/frescobaldi) or writing to <info@frescobaldi.org>.

As a student you will work for three months on a specific task within Frescobaldi, with one dedicated mentor assigned to you and of course the user and developer community of both Frescobaldi and [LilyPond](http://lilypond.org) ready to assist you.

See the section [Student Guidelines](#user-content-student-guidelines) below for specific details about our expectations from students.

## Project Ideas 2017

Below is a list of project ideas that could be done as a GSoC project, but you are free to suggest other development as well. The projects are not laid out in detail to leave room for individual suggestions and discussion.

Frescobaldi and its underlying `python-ly` library are written in Python 3, the GUI application being built on PyQt5. So these two tools are the basic requirement for *any* project. More specific requirements are listed with each project.

### New Features / Frontend Improvements

#### Enhancing the Manuscript Viewer

A relatively new feature in Frescobaldi is the *Manuscript Viewer* which allows to see the model from which the music is copied side by side with the engraved score. While already very useful for integrating workflows the tool can be massively extended, some of the desired features being:

* Maintain alternative manuscripts for the same score (e.g. manuscript and printed edition)
* Marking up the manuscripts to locate specific measures. This will allow
    * synchronising the manuscript view with the input file and the view of the engraved score
    * displaying variants for a given measure/region
    * maintaining engravings that match the line/page breaking of the different manuscripts. 
      Engraving can be done in the background, so switching the displayed manuscript immediately
      switches to the corresponding score view
      the background

*Other Details:*

* *Difficulty:* medium/hard
* *Requirements:* 
    - Creating graphical tools to mark up an image
    - Understanding point-and-click
    - Understanding the document tree
* *Mentor:* Urs Liska

---

#### Improve MIDI/Sound Support

Although audio playback is not part of LilyPond's original design and use case it can be an
important part of a toolchain. We have a lot of enhancements to playback support in mind for
Frescobaldi. These include:

* Make sure that sound can be played out-of-the-box. Select the
  best MIDI player available (TiMidity or FluidSynth) and run it with the
  arguments to use the best sound server available. 
* Research ways to improve sound quality. If Frescobaldi cannot make some adjustments
  automatically (e.g. root permissions are needed, TiMidity needs to be
  recompiled), document those limitations. 
* Provide a user interface to
  allow choosing between the automatic and the manual MIDI settings.
* Provide a user interface for managing MIDI players and soundfonts/libraries
* Improve `articulate.ly`, the LilyPond package that improves the performance aspects
  of MIDI output. 

*Other Details:*

* *Difficulty:* medium
* *Requirements:*
    - MIDI/sound technology
    - interaction with (the different) operating systems' tools
* *Mentor:* **Pavel Roskin**

---

#### Add Support for Version Control (Git)

LilyPond projects can benefit extremely from version control, and many power-users rely on managing their projects with Git or other systems. It has for quite some time been on Frescobaldi's wish list to support Git workflows, and initial support has been implemented in the development version (if you run Frescobaldi from its Git repository you'll have a `Git` menu allowing you to choose from which branch Frescobaldi is run).

The first task for this project is to review the started `vcs` module and make it more robust. From this support for using Git for *document* managing has to be added. We'd like to see features like:

* Displaying a diff to visualize current edits (inline or in a separate dialog)
* Support for basic Git commands (commit/merge/rebase/reset/pull/push)
* Support for (partial) staging and discarding
* A `git blame` interface
* Managing branches
* Maintaining versions of a PDF to quickly compare

The actual list of features is of course open to negotiation

*Other Details:*

* *Difficulty:* medium
* *Requirements:*
    - Understanding of version control
    - Creativity in understanding/imagining possible workflows
* *Mentors:* (Urs Liska), **NN**

---

#### Implement a System to Handle Scores System by System

One of the issues with working with LilyPond is the compilation time. One way to improve this is *partial compilation* and handle scores system by system instead of page by page. This project is very ambitious because it involves work on Frescobaldi, Frescobaldi's interaction with LilyPond, LilyPond user space programming, and maybe modifying LilyPond itself. But parts of the LilyPond-related work can also be deferred to the LilyPond community.

The idea behind this project is the implementation of a music viewer that doesn't display pages but sees a scores as a continuous sequence of systems that are stitched together. LilyPond can produce such a sequence of files, and it can be made aware of the moments of each line break. That way only systems have to be recompiled that are affected by a modification, thus saving significant waiting times. Optionally there could be new engraving modes in LilyPond that don't try to optimize the line breaking, saving even more time, at least while in content editing mode.

The project is fairly complex and has many more aspects than could be listed on this page. So if you are interested in this *please* get in touch with us as early as possible to evaluate options and discuss the topics *before* you write an application.

*Other Details:*

* *Difficulty:* hard
* *Requirements:*
    - LilyPond/Scheme
    - possibly C++ if it's necessary to modify LilyPond itself
* *Mentors:* **NN** (, Urs Liska)

---

#### Add a User Interface for (Selected) openLilyLib Tools

[openLilyLIb](https://github.com/openlilylib) is a powerful package infrastructure for extending LilyPond functionality. There is a "snippets" repository but also a number of dedicated packages like [scholarLY](https://github.com/openlilylib/scholarly) (annotating scores), [page-layout](https://github.com/openlilylib/page-layout) (managing alternative line/page breaking) or the [edition-engraver](https://github.com/openlilylib/edition-engraver). More will certainly follow, adding convenient support for e.g. contemporary notation, stylesheet handling and many others.

The project should build on a new Add-on infrastructure in Frescobaldi (**Note:* this is not implemented yet, it's *essential* to check back with us before applying for this project) and add a new tool widget providing access to openLilyLib's functionality: First the package management (installing/updating and making available to LilyPond), then with configuration/editing interfaces for selected packages (e.g. "enabling the edition-engraver and configuring targest", "managing line breaks", "navigating and editing annotations" etc.)

*Other Details:*

* *Difficulty:* medium
* *Requirements:* 
    - Critical thinking about designing user interfaces
    - Understanding of how LilyPond and Scheme interact
* *Mentor:* Urs Liska

---

### Backend Improvements

#### Understanding of the Document Tree

Frescobaldi builds an internal tree structure representing the document and uses this
for many editing operations. We have several wishes how this can be significantly improved.

* The tree structure should be able to als *write* a LilyPond document from scratch.  
  This will make it possible to implement ways to generate LilyPond music.
* Small changes to the document, i.e. to individual notes, should trigger an update
  to the document, without having to build the whole tree again.
* Make building that tree structure (and other expensive operations, e.g.  
  for syntax highlighting and autocompletion) take place in a background thread.

*Other Details:*

* *Difficulty:* hard
* *Requirements:*
    - Understanding of trees
    - XML and related concepts
* *Mentor(s):* **NN**, (Wilbert Berendsen)

---

#### Improve/Extend Export to MusicXML

There is experimental support for exporting scores to MusicXML. So far there is limited coverage that should be extended, and the export should become more robust with regard to unconventionally organized input files. Several strategies can be thought of in that regard.

*Other Details:*

* *Difficulty:* easy to hard (depending on the targeted improvements)
* *Requirements:*
    - MusicXML
* *Mentor:* Peter Bjuhr

---

### "Stash" (potentially unmaintained but still interesting project ideas)

- finish syntax highlighting/parsing html, latex, docbook and build proper
  lilypond-book support
- design a PDF format showing the music and including the source files
  so that that could become the preferred format for exchanging music,
  handling files originating from a library intelligently (I.e. depend
  on it, or include it). File extension would be .PDF of course, but
  Frescobaldi could open it, and automatically extract all files in a
  sentible place. Saving the document would run LilyPond in publish
  mode and store everything (maybe even the point and click areas!)
  in the PDF file.  
- move snippets over from current QSettings storage to a location on
  disk, make it possible to have a web resource for snippets that can
  be used by Frescobaldi automatically from a remote resource, e.g. a
  githup repository, where users can add snippets (requires thinking
  about a structure that promotes quality but also predictability).  
  *Question:* this seems to be too small for a GSoC project

## Student Guidelines

### Before You Apply

If you are interested in participating in GSoC working on a *Frescobaldi* project you have to submit a good
application through the GSoC web interface. But it is strongly recommended to get in touch with us beforehand.
We are ready to help you with any questions you may have, but it is part of the program that you do the heavy
lifting in that stage yourself.

First of all you need a working knowledge of the Frescobaldi program, so you have to install it first,
preferrably from the Git directory. For this you have to clone both Frescobaldi's Git repository and that
of [python-ly](https://github.com/wbsoft/python-ly) and then follow the directions for Frescobaldi 3 on http://www.frescobaldi.org/download. In case you experience problems with the Python-Poppler-Qt5 package you
may have to compile that from [source](https://github.com/wbsoft/python-poppler-qt5) as well.  
**TODO: Question:** Can development be done (i.e. installed from Git) on Mac as well? I think so, but I'm not
sure if that needs special indications.

From this working knowledge and the project ideas above you should make up your mind about what functionality
you're interested to work on. Approaching us with messages indicating a general interest in GSoC participation
without any signs of specific interest are not too helpful for us.

For a first investigation in how the code is organized you should investigate the
[README-development](https://github.com/wbsoft/frescobaldi/blob/master/README-development) file, which gives
quite a lot of information and should get you started, at least to the point where you can ask specific
questions.

With that in mind you should then write a message to the mailing list or email address stated at the top of this
page. As said, you are expected to do most of the work independently, even at this stage, but we're always there
to assist you.

### If You're Accepted

If you are accepted to the program you will have one mentor explicitly assigned to your project. With this mentor you will have to agree upon a communication strategy, be it emails, chatrooms, issue trackers or voice/video chats. Regular communication is absolutely crucial for the success of a GSoC project so you are strictly required to keep talking to your mentor. But keep in mind that your mentor has explicitly taken over the responsibility for your project, and, while he or she isn’t paid for this activity like you are, you are still entitled to get regular attention from them.

In order to get support from your mentor you have to give them a chance to follow your progress and efforts. Therefore it is important to regularly commit your changes to the versioning repository you are working on. Don’t hesitate making unfinished code available because you are afraid of criticism, and don’t suppress questions because you think they might be considered stupid. But ideally your code should at any time be accompanied by compatible testing code. Your mentor may not be able to properly assess your code by only reading it without the opportunity to apply it in a real example.