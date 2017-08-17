**Note:** *This is a copy of the original project plan and will be updated as the final submission URL*

## Intro

This wiki introduces the motivation, design and assumed technical solutions of the GSoC project *Adding Git Support*. Related timeline and the student's (Wen Xin) contact information are included. The major purpose of this wiki is to introduce the project *Adding Git Support* to developer community and users to gather possible ideas and advice. It will also work as a record of the roadmap that we may reference and revise in future discussion.

## Project Purpose

Applying version control for Lilypond files has been discussed in Lilypond community for several years. No matter you are working on yourself or working cooperatively with others, using version control would benefit you. There are detailed reasons in this blogpost [*Why Use Version Control for Engraving Scores?*](http://lilypondblog.org/2014/01/why-use-version-control-for-engraving-scores/).

Frescobaldi is positioned as a Lilypond editor. It is natural to think about bring version control support into Frescobaldi. There has been discussions about which version control system should be supported (Git, Mercurial...), how we should integrate these version systems (shell-out and reparse, integrate a library or write it ourselves), what specific functionalities should be support in Frescobaldi (stage, commit, pull, checkout...).

Finally we agreed on a plan which shell-out Git prints, reparses and displays them in Frescobaldi to help users. We decided on Git because it is the most widely used version control system. After the investigation on Sublime's Git package, we find that shell-out prints from Git's binary executive file is a common solution. Git defines a set of formats of its output result and remains consistent among different distributions. This also gives us the confidence of overcoming the possible adapting problems.

There are a bunch of operations in Git. Only part of them should be integrated into Frescobaldi. We imagine a version control workflow. And based on the workflow we select several functionalities: Users will get hints of which lines are modified, deleted or new added on the sidebar while editing files from a Git initialized root. They can stage, unstage, discard changes partially or totally in Frescobaldi. They will  be able to check a file's three states "HEAD, Index and Working" through several clicks. Basic commit operation will be supported too. With help of this support, users can finish most of their Git operations inside Frescobaldi while the more complicated are left to specialized Git tools.

## Project Intro

The GSoC 2017 project *Adding Git Support* is designed based on a Git workflow. Through the workflow we extract the required functionalities. Most of these functionalities will appear as new added widgets. We give our design drawings here. Since most of the design drawings are not decided, there are also pictures of other editors which we take as references. Concerns of the possible problems are also included in this section.

### The Git Workflow

According to Git's [*official book*](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics), a file can have three states: committed, modified and staged. They are stored accordingly in the .git directory(HEAD), working directory, and the staging area(Index).

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/file-status.png)

And we name a file's three view `HEAD`, `Index`, `Working`.

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/view-name.png)


Around the three states of a file. A work-flow can be constructed by adding operations on them. These operations are considered should be supported in Frescobaldi.

![](http://oq5gcgc8d.bkt.gdipper.com/fres%20%283%29.png)

**Note** `unstaged` can be a state of a file which represents the same state of a file as the term *modified*.  But here `unstage` is used to describe the operation of discarding the changes that has been staged into Index.

Consider a scenario below may help you understand the Git work-flow:

A musician opens a LilyPond file (git initialized) in Frescobaldi which he has been work on it for a while. He writes a few bars of music and changes some scores. The lines he edited are shown clearly in different colors in the gutter. He reviews these edited lines. There are some unsatisfying changes. And some lines are marked as modified because of a few unintentionally added spaces. He clicks at the gutter to call an inline editor out and then discard these changes. Now he is satisfied with the edited file.  With a click in context menu, he stages the whole file. He switches into Index view to see what is going to be committed. It seems that modifications and new added lines should be committed separately. The gutter in Index view also shows changed lines. He opens the inline editor in Index view and do “unstaging” (discarding actually) operations on new added lines. After that there are only modified changes in Index view. He engraves the Index code. It looks great in music view. So he commits it. Back to Working view, the new added lines are still here. He stages these lines and then commits the new Index file. He finishes his work today with two commits added.

### Features and Technical solutions

Git command module. A module providing the git command interface for other modules. Including the following functionalities.
- a pure git command function.
    - cross-platform support
    - encode-decode support
    - asynchronous execution support
- basic git operations
    - get current branch
    - get current working file's git status
    - git diff (working vs Index, working vs HEAD, Index vs HEAD)
    - git commit
    - ...

Working view, Index view and HEAD view
- three views of current file and corresponding music views.
- optional: HEAD view and Index view will be shown from new created temp files. A caching system to cache LilyPond files and pdfs is considered.

Git info
- display current file's git status: *untracked*, *unmodified*, *modified*, *staged*, *staged modified*
- display current branch

Git diff in gutter (Working vs. Index, Working vs. HEAD, Index vs. Working)
- Working vs. Index, Working vs. HEAD in Working view.
- Index vs. Working in Index view
- implement a new widget in sidebar rather than changing the numberarea module

Git diff inline
- extract the modified and deleted lines from "git diff" output and display them inline in the editor

Git diff inline editor (Working view)
- users can partially (in line or hunk) stage changes in Working view
- users can partially (in line or hunk) discard changes in Working view
- "Ctrl + z" undo operation support

Git diff inline editor (Index view)
- users can partially (in line or hunk) unstage changes in Working view
- "Ctrl + z" undo operation support

Git commit
- provide a pop out window listing the staged files and asking for commit message for commit operation
- optional: display git diff in a meaningful way


### The GUI Design

**Git info**  

`Master` is the branch we are working on. The file's state is `modified`. Five lines have been modified.

![](http://oq5gcgc8d.bkt.gdipper.com/git-info.png)

**Git diff in gutter**

I collect three styles for choosing.

Indicate a line's Git status through coloring the line number and a colored bar aside.

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/11.jpg)

Only colored bar aside

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/12.jpg)

Only colored symbols aside

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/13.jpg)

**Git diff inline editor**

We intend to implement an inline editor inside Frescobaldi. It divides the changes by hunk of code. When you've called out an inline editor, you are operating directly on a hunk of several lines. For example, in Working view, you can stage or discard a certain hunk.  

1 My design in the proposal.

It displays a inline editor inside the editing area. In Working view, you will see two buttons on the bottom: `Discard` and `Stage`. You can discard or stage this hunk.

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/d1.jpg)

If you select some lines inside the editor. When you click the `Discard` or `Stage` then only the selected lines are discarded or staged.

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/d2.jpg)

When *line 14* has been changed, it displays the previous code under current code. And it marks the changed part in different color.

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/d3.jpg)

If we deleted original *line 13* and *line 14*. We can check deleted lines through inline editor.

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/d4.jpg)

There are several different designs for this functionality that we can find on internet.

2  Split the window to show Git diff.

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/r2.png)

3 Pop out a dialog show the previous code here.

![](http://oq5gcgc8d.bkt.gdipper.com/GSOC/wiki/r1.jpg)



### Problems and Concerns

1. For the inline editor, I haven't find a feasible way to implement the inline editor exactly as the design I made. Currently I prefer to pop out a dialog, just like what the above picture describes.  



## Schedule

**May 4 - May 29**
- Read and tweak the code in *main.py mainwindow.py, layoutcontrol, musicview, vcs, sidebar, widgets*.  


- Understand the structure of Frescobaldi. Learn to integrate a new module gracefully.

    >I'm learning Python and Python design pattern.

    >Through working on [PR #941](https://github.com/wbsoft/frescobaldi/pull/941), I've learnt the related code.

- Collect and discuss the details in implementing plan
    >Still in progress

- Finalize on a work plan

   There must not be any ambiguity relating to implementation details at this point of time

**May 30 - Jun. 11** Implement the "Git command module"

**Jun. 12 - Jun. 13** Test "Git command module" in different platforms.

By this time, it can provide following functions:
- check whether the working directory is git initialized
- get current branch
- get current file's git status (untracked, unmodified, modified, staged, modified staged)
- get current file's corresponding Index file and HEAD file
- get diff results of Working vs. Index, Working vs. HEAD, Index vs HEAD
- execute "git commit" command
- execute "git stage" command

**Jun. 14 - Jun. 15** Implement "Git info"

**Jun. 16 - Jun. 25** Implement "Git diff in gutter"

**Jun. 26 - Jun. 28** Phase 1 Evaluation

**Jun. 29 - Jun. 30** Buffer time

**Jun. 30 - Jul. 2** Implement the information extraction function of “Git diff inline”

By this time, we can extract new added, deleted, modified lines from "git diff" output. And we can get exactly which word is modified in modified lines.

**Jul. 3 - Jul. 5** Implement "Git diff inline" display

**Jul. 6 - Jul. 16** Implement  "Git diff inline editor (Working view)"

**Jul. 17 - Jul. 23** Implement "Git diff inline editor (Index view)"

By this time, we can call inline editors out in Working view and Index view.

**Jul. 24 - Jul. 26** Phase 2 Evaluation

**Jul. 27 - Jul. 28** Buffer time

**Jul. 29 - Aug. 2** Implement "Git commit"

**Aug. 3 - Aug. 13** Release test version to developers. Test functionalities in different environments.

**Aug. 14 - Aug. 20** Revise the code and bug fixes

**Aug. 21 - Aug. 29 Final Week** Buffer time

## Contact Information

**Student Name** Wen Xin

**Student Email** wx@whensean.com

**Student Location**  Beijing, China GMT/UTC+08:00

## Related Links

Discussion thread during application period:

[Interested in contributing to Frescobaldi in GSoC 2017](https://groups.google.com/forum/#!topic/frescobaldi/EOkNL1yHCWo)

Issues in Fresocbaldi's github issue list:

[Issue 102](https://github.com/wbsoft/frescobaldi/issues/102), [Issue 216](https://github.com/wbsoft/frescobaldi/issues/216),  [Issue 938](https://github.com/wbsoft/frescobaldi/issues/938),  [Issue 939](https://github.com/wbsoft/frescobaldi/issues/939), [Issue 940](https://github.com/wbsoft/frescobaldi/issues/940)

Blogs on *Scores of Beauty*

[Why Use Version Control for Engraving Scores?](http://lilypondblog.org/2014/01/why-use-version-control-for-engraving-scores/)
