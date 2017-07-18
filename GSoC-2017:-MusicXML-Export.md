## Intro
This wiki introduces the GSoC project Improving MusicXML Export. As the title suggests, this project aims to improve the export to MusicXML feature.

## Motivation
[MusicXML](http://www.musicxml.com/) is a XML-based format adopted for many score writing programs, music OCR and sequencers, making it a viable format to import and export scores through different softwares.

There is already a support for exporting lilypond scores to MusicXML through the [python-ly](https://github.com/wbsoft/python-ly) package, but the coverage is yet limited and it is not able to interpret and export all lilypond features, making it unable to export some scores.

## Project goals

This project aims to improve the export to MusicXML feature. In order to specify how it will be done, a list of the most important goals to be achieved is disposed below:

+ Increasing coverage: Mapping the unsupported features will be the starting point for learning more about the MusicXML export and Frescobaldi itself;
+ Fixing errors: Identifying and fixing issues causing the converter to crash;
+ Making it smarter: LilyPond is a powerful language and allows writing a music piece using multiple equivalent notations, and interpreting music expression in its various formats demands a smart algorithm.

## Schedule 

##### May 4 - May 29
+ Discuss thoughts and ideas with the Frescobaldi community;
+ Set up and run Frescobaldi/python-ly from source;
+ Mapping unsupported features;
+ Understand how Frescobaldi works to implement the desired changes.

##### May 30 - June 10
+ Fixing bugs and errors;
+ Increasing coverage : implement \break, \breathe, \partial, \dorian.

##### June 11 - June 24
+ Export \markup to MusicXML.

##### June 25 - June 30
+ Discussion about how to make it smarter.

##### July 01 - July 31
+ Implement a smarter bar division parser (without the need to use the PipeSymbol (|)).

##### Aug. 1 - Aug. 13 
+ Tests and feedback from other devs.

##### Aug. 14 - Aug. 20 
+ Refining and finishing pending tasks.

##### Aug. 21 - Aug. 29 
+ Final Week!

## Results

The implemented features are listed below:

+ [#97](https://github.com/wbsoft/python-ly/pull/97) \break support: \break is a LilyPond command that allows to manually force a line break.

+ [#100](https://github.com/wbsoft/python-ly/pull/100) \dorian support: LilyPond allows to specify the mode as \major and \minor, regarding to the key signature pitch. Is also possible to specify *church modes* by using the following commands: \ionian, \dorian, \phrygian, \lydian, \mixolydian, \aeolian, and \locrian. Only \dorian command is implemented, but the same logic can be extended to other modes.

+ [#101](https://github.com/wbsoft/python-ly/pull/101) \breathe support: \breathe is a command used to insert a breath mark.

+ [#103](https://github.com/wbsoft/python-ly/pull/103) \markup support: LilyPond allows using markup syntax to typeset text.

+ [#104](https://github.com/wbsoft/python-ly/pull/104) \mark support: To add a rehearsal mark in LilyPond \mark command is used. The mark is incremented automatically if you use \mark \default (skipping the letter 'I'), but you can also use an integer argument to set the mark manually.

+ [#108](https://github.com/wbsoft/python-ly/pull/108) \compressFullBarRests support: This command allows writing full-measure rests.

+ [#109](https://github.com/wbsoft/python-ly/pull/109) Improve Mediator.scale_rest(): A proposed solution for [#107](https://github.com/wbsoft/python-ly/issues/107).

+ [#111](https://github.com/wbsoft/python-ly/pull/111) Stem direction support: Specifying the direction of the note stems is possible through the commands \stemUp, \stemDown and \stemNeutral.

