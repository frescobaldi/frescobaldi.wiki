This page gives a number of guidelines for students and mentors of GSoC projects within Frescobaldi and LilyPond. As they are a work in progress the page not considered to be a binding “contract” but everybody is strongly encouraged to adhere to and live by these guidelines, which are distilled from previous experience and the experience of many other organizations as found on the GSoC mentors' mailing list.

There are obviously more rules that apply for students than for mentors, which is mainly due to the fact that the student is the one who gets paid while the mentor is not. But of course we try to establish a fair relationship, and if you are a student and have the impression there should be an additional mentor rule don't hesitate to ask about it.

## Communication

There is always at least one mentor assigned to each student, and students are always entitled to personal attention by their mentors. But GSoC is all about community and therefore all communication should be public as far as reasonably possible. Any discussion about code, implementation strategy, plans or user interface should take place on the respective mailing lists or issue trackers, which helps the student to be integrated in the community, relieves the mentor a little bit and will likely result in better support for the student.

The appropriate places are

*For Frescobaldi:*

* The [Frescobaldi user mailing list](https://groups.google.com/forum/#!forum/frescobaldi)  
  This is a good place to discuss things that are of interest for Frescobaldi *users* who may also give
  feedback with regard to Frescobaldi user interface questions
* The [Frescobaldi issue tracker](https://github.com/wbsoft/frescobaldi/issues) and
  the [python-ly issue tracker](https://github.com/wbsoft/python-ly/issues)  
  These are the places to discuss coding specific questions about Frescobaldi and python-ly
* The [lilypond-user mailing list](https://lists.gnu.org/mailman/listinfo/lilypond-user)  
  where questions may be discussed that relate to what LilyPond users might expect from Frescobaldi

*For LilyPond:*

* The [lilypond-devel mailing list](https://lists.gnu.org/mailman/listinfo/lilypond-devel)  
  is the main discussion forum for topics related to LilyPond development
* Depending on the scope of the question the lilypond-user or the
  [bug-lilypond](https://lists.gnu.org/mailman/listinfo/bug-lilypond) lists may also be appropriate.

#### “Community Mentors”

For 2018 we create the new inofficial “GSoC role” *Community Mentor*. Community mentors are power users who may or may not be programmers. They do not have to be able to implement the project in question or to review the code, but they are experts in the *use case* of the planned functionality. In a way their role is vaguely similar to that of a “product owner” in agile development.

The Community Mentors' primary task is *communication*. They are are responsible for keeping student and mentor talking, to each other but also to the user and developoer community. They are there to discuss the design of the features, to practically test the intermediate results and to ensure this discussion isn't buried in-between the student and the mentor.

Having Community Mentors is an experiment through which we hope

* to keep communication between student and mentor active
* to prevent projects to get out of track
* to ensure the projects are closely related to the needs of the user community
* to intensify the engagement of the user/developer community with GSoC
* lower the bar for power users to volunteer as mentors

## Bonding Period

#### Community Integration

GSoC is about getting students to become familiar with open source development, for which it is crucial
to become a member of the user and developer community. The past has shown that this is not possible without
regular public communication. So apart from what is said in the previous section we expect the student to do
the following during the Bonding Period before coding actually starts:

* Write a proper introduction on the project's mailing list (doesn't have to be extremely long but should
  give the audience a good idea about the student and the project).
* By the end of the bonding period the student should have completed a post on
  [Scores of Beauty](http://lilypondblog.org) (or another blog) introducing the project. In order to be
  successful this does not have to be published by the end of the bonding period. Of course the student
  will get any necessary technical support and stylistical review.
* Engage in public discussion on the project's mailing list. This can include questions about the student's
  own GSoC project but should definitely include unrelated topics as well, i.e. commenting on other users'
  questions. It is not necessary to be able to *answer* such questions, engaging in the discussion is
  sufficient.

The last item can't be evaluated in numbers but we expect to see the activity. The community should have become familiar with reading posts from the student by the end of the bonding period.

#### Set-up

The second task for the Bonding Period is setting up the working environment. When the coding starts there should be no questions left about tools and basic workflow procedures (IDE, Git committing, review process etc.). But students should be aware that they are considered *students*, not hired professionals, so it is perfectly OK having to *ask* about these things. So if anything is unclear about setting up the working environment please ask, and preferably early in the process.

#### Project Plan

During the bonding period the mentor and the student should (publicly) agree upon a development plan, which should be made visible in an appropriate place (e.g. a Wiki page or a milestone on an issue tracker). However, as this is not a commercial implementation commission but a student's project both parties acknowledge that there is some flexibility to it and the plan can be updated throughout the project. If it turns out that despite sufficient work development proceeds slower than anticipated failing to implement items from the plan doesn't imply failing the student. OTOH if the tasks prove easier than thought we expect the student to continue to work for the whole three months, tackling additional tasks that have to be discussed.

## Coding Period

#### Coding Style

Each software project has their coding styles, which may or may not be what a student is used to. Please be sure
to look at existing code and adhere to any styles as closely as possible. Please also read the appropriate contributors' information ([Frescobaldi](https://github.com/wbsoft/frescobaldi/blob/master/README-development) and [LilyPond](http://lilypond.org/doc/v2.19/Documentation/contributor/index.html)). Sometimes the mentor or other developers will complain about coding style issues in a student's contribution - please do *not* take these personally, this is a necessary aspect of open source development.

#### Version Control Strategy

Both Frescobaldi and LilyPond are developed using Git. The student will receive the appropriate access to the repositories and should make responsible use of it (e.g. no unsolicited pushing to `master` or pushing modified commits without prior discussion etc.). All development takes place on dedicated feature branches which will be integrated using the project's review process (Pull Requests (Frescobaldi) and Rietveld code review (LilyPond)).

*Merging*

The actual strategy has to be discussed for each individual project, but in general we suggest to merge code as early as possible. This means that if a project allows to be integrated iteratively, feature by feature, new code should be integrated in the general code base as soon as it's ready, not as one big chunk at the end of the project. This reduces the risk of not getting the student's code into production (as has been the case with several previous projects) but most importantly it will make the student's contribution part of the official project as soon as possible.

*Committing and Pushing*

Regardless of the merging strategy students are encouraged to commit often and also to *push* often. Don't be afraid of showing incomplete code. Nobody expects you to produce perfect code on first try, but when you make it available others can look at the code and make comments. In general, anything except explicit “WIP” commits should always be pushed.

*Commit messages* should always be meaningful (except in really trivial cases). You may find that not all existing commit messages in the project meet that expectation, but please consider just “doing it better” ;-)

*Tests* or *examples* should always be up-to-date with the actual code. Mentors and others must be able to test the code and not have to assess the work by merely reading the code. So if changes to the code require changes to tests/examples these have to be updated as well, preferably in the same commit. Missing out on this (of course it depends very much on the type of contribution at hand) may prevent the mentor from properly reviewing the code.
