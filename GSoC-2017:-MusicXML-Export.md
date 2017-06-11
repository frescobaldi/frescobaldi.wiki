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
