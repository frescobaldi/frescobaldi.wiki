## Adding Git Support - Wen Xin


>*Just an idea:*  
>I don't know which package is responsible for it, but in my Atom installation the Git state of each line is indicated not through some extra object (like a dot or a bar) but by coloring the line numbers. This may be a very elegant and space-saving solution that may even be easier to implement.

I can imagine the picture. I didn't find this package on my Atom (Linux).  Could you please provide me a picture of it?

I made a frame for this wiki below. Then my work is to fill it step by step. Any advice is welcome!


## Intro
> Introduction of this wiki: its purpose and content.

This wiki introduces the motivation, design and assumed technical solutions of the GSoC project *Adding Git Support*. Related timeline and the student's (Wen Xin) contact information are included. The major purpose of this wiki is to introduce the project *Adding Git Support* to developer community and users to gather possible ideas and advice. It will also work as a record of the roadmap that we may reference and revise in future discussion.

## Project Purpose
 > Aiming to explain why we chose this idea as an GSoC project.

 > Introducing how will this project help users.

Applying version control for Lilypond files has been discussed in Lilypond community for several years. No matter you are working on yourself or working cooperatively with others, using version control would benefit you. There are detailed reasons in this blogpost [*Why Use Version Control for Engraving Scores?*](http://lilypondblog.org/2014/01/why-use-version-control-for-engraving-scores/).

Frescobaldi is positioned as a Lilypond editor. It is natural to think about bring version control support into Frescobaldi. There has been discussions about which version control system should be supported (Git, Mercurial...), how we should integrate these version systems (shell-out and reparse, integrate a library or write it ourselves), what specific functionalities should be support in Frescobaldi (stage, commit, pull, checkout...).

Finally we agreed on a plan which shell-out Git prints, reparses and displays them in Frescobaldi to help users. We decided on Git because it is the most widely used version control system. After the investigation on Sublime's Git package, we find that shell-out prints from Git's binary executive file is a common solution. Git defines a set of formats of its output result and remains consistent among different distributions. This also gives us the confidence of overcoming the possible adapting problems.

There are a bunch of operations in Git. Only part of them should be integrated into Frescobaldi. We imagine a version control workflow. And based on the workflow we select several functionalities: Users will get hints of which lines are modified, deleted or new added on the sidebar while editing files from a Git initialized root. They can stage, unstage, discard changes partially or totally in Frescobaldi. They will  be able to check a file's three states "HEAD, Index and Working" through several clicks. Basic commit operation will be supported too. With help of this support, users can finish most of their Git operations inside Frescobaldi while the more complicated are left to specialized Git tools.

## Project Intro

> It is divided into four parts.

The GSoC 2017 project *Adding Git Support* is designed based on a Git workflow. Through the workflow we extract the required functionalities. Most of these functionalities will appear as new added widgets. We give our design drawings here. Since most of the design drawings are not decided, there are also pictures of other editors which we take as references. Concerns of the possible problems are also included in this section.

### The Git Workflow

> The project is based on a git workflow. We should introduce the workflow first.

According to Git's [*official book*](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics), a file can have three states: committed, modified and staged. They are stored accordingly in the .git directory, working directory(the working tree), and the staging area.

![](http://oq5gcgc8d.bkt.gdipper.com/fres%20%284%29.png)

Around the three states of a file. A work-flow can be constructed by adding operations on them. These operations are considered should be supported in Frescobaldi.

![](http://oq5gcgc8d.bkt.gdipper.com/fres%20%283%29.png)

*`unstaged`* can be a state of a file which represents the same state of a file as the term *modified*.  But here *`unstage`* is used to describe the operation of discard the changes that has been staged into a staged file.

Consider a scenario below may help you understand the Git work-flow:

> A musician opens a LilyPond file (Git initialized) in Frescobaldi which he has been work on it for a while. He writes a few bars of music and changes some scores. The lines he edited are shown clearly in different colors in the gutter. He reviews these edited lines. There are some unsatisfying changes. And some lines are marked as modified because of a few unintentionally added spaces. He clicks at the gutter to call an inline editor out and then discard these changes. Now he is satisfied with the edited file.  With a click in context menu, he stages the whole file. He switches into `staged view` to see what is going to be committed. It seems that modifications and new added lines should be committed separately. The gutter in `staged view` also shows changed lines. He opens the inline editor in `stage view` and do “unstage” (discarding actually) operations on new added lines. After that there are only modified changes in `staged view`. He engraves the staged code. It looks great in music view. So he commits it. Back to `modified view`, the new added lines are still here. He stages these lines and then commits the new staged file. He finishes his work today with two commits added.








### Specific Features and Technical solutions

Specific functionalities I will implement (mostly the same in my proposal). What techniques are needed.

### The GUI Design

Giving a visual impression of what we will build. It will consist of several diagrams of the imagine GUI.

I will also provide some pictures of similar functionalities in other editor (Atom, Sublime) for comparing and choosing.

### Problems and Concerns

My concerns about the problems I will meet. The problems I'm facing.

## Time Plan

Nearly the same as the timeline in my proposal. But we should discuss it then.

## Contact Information

My name, email, work time.

## Related Links

Discussion links in our forum.

Related issues in this repo's issue track.
