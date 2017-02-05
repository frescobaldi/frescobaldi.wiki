## GSoC Application TODO List

### Organization questions

For our application as a mentoring organization we need to answer the following questions **by Feb 9**:

#### Why does your org want to participate in Google Summer of Code?

*Frescobaldi* wants to become part of Google Summer of Code in order to:

* add / extend important features (change this?)
* recruit new contributors
* make it possible to get additional things done (remove this?)
* socialize (as a project) with the Open Source world

> (j.s.) In one of the other changes, I added "add / extend important features" which is basically the same as "make it possible ..." but a little less vague. Not sure if that wording exactly works though. In any case, the list of *functionality + socializing as a project + recruiting contributors* looks good to me.

Started in 2008, Frescobaldi was basically a single-developer project for several years, until a number of contributors started to work on it more or less regularly. With our participation in GSoC 2017, its additional "manpower" from the student(s) and increased commitment from the mentors and other developers, we expect to boost development and to bring a number of roadmap items on the way that go beyond the actual student projects.

>>> (j.s.) "maybe" conveys uncertainty, how about ".. will bring our project forward in exciting new ways" or something more positive/hopeful

>> (u.l.) In the actual application form I had already removed this paragraph completely already and introduced the following paragraph with "On the other hand we think". What do you think?)

> (j.s.) Ah, yes that reads better. I would be more assertive, too, and do without "we think that" - straight up "On the other hand, working on Frescobaldi ..." or perhaps "On the other hand, we see Frescobaldi as a ..."?

On the other hand, working on Frescobaldi is a good opportunity for students because its code
is quite accessible. Python and PyQt make for an easy learning curve, 
and our code base is structured so that new contributors can quickly get (and have gotten in the past) to the point of producing satisfying results. A very welcoming and supportive communication culture in our developer community adds to that.

>>> (j.s.) we could add to the last sentence something about the community support for new contributors as well, maybe an estimate of the number of contributors who are regularly involved and available for newcomers to approach for advice etc.

>> (u.l.) I wouldn't print numbers here because they are rather small :-( Maybe something like "A very welcoming and supportive communication culture in the developer community adds to that."? 

> (j.s.) Yes, that works

#### How many potential mentors have agreed to mentor this year?

We should list them by name here (it's a temporary page anyway that is to be deleted when the form is completed):

* Urs Liska
* Joram Berger
* Pavel Roskin
* Peter Bjuhr **(?)**

#### How will you keep mentors engaged with their students?

We will require them to report back regularly (bi-weekly **(?)**), both on actual progress of their students and on communication with their students. Apart from that we know that our mentors agreed upon mentoring for specific projects they are personally interested in and assume *they* will not need any special motivation.

#### How will you help your students stay on schedule to complete their projects?

We will install a set of guidelines and rules requiring them to report back very regularly with their mentors. Additionally we will encourage them to commit and push their code very often, even in draft state. Continuous peer review and discussion will be required to happen in our Github interface.

#### How will you get your students involved in your community during GSoC?

As part of the bonding period we will require the students not only to introduce themselves but also to engage in general usage and development discussion. We will make explicit that this will be part of the student's evaluation. Also during the coding period we will require the students to open up the mentioned code review to the developer community *and* to engage in usage and development discussion on the mailing list and the Github issue tracker. The required frequency of communication that is unrelated to the project itself will be lower than in the bonding period but it will still be part of the student's explicit obligations.

In addition we will ask students to publish blog posts before and after the project (and of course they are free to write in-between as well).

#### How will you keep students involved with your community after GSoC?

- by building strong relationships between students and their mentors, as well as with the larger community
- reaching out to students for code review on future changes to their work
- providing continued mentoring and inclusion (in new projects?) after GSoC

>>> (j.s.) I see this and will suggest something more specific tomorrow. But I think we could say probably something generic about how the tasks we choose are in general ones that are related to other current needs etc, so: since we encourage students especially interested in the specific tasks for which they are applying, their continued interest is expected (and encouraged) as well. Also we can clarify our intention of using GSoC as a starting point for new contributors (even if students don't become *core* contributors) and not simply one-off contributors.

>> (u.l.) The problem with this approach is that it's maybe too generic. Doesn't this boil down to something like "our project is so great and the GSoC tasks are so interesting that people *will* stick to the project anyway"?

> (j.s.) True. It's tricky because there is not way to officially / formally *require* continued involvement. Um... how about some bullet points (wording isn't great though)

#### What year was your project started?

2008 **(?)**

#### Anything else we should know?

*Frescobaldi* essentially is an IDE for projects written in the input language for the GNU LilyPond notation software. This means that our comparably small project (user/developer) community is tightly integrated with the much broader LilyPond community with whom we're in permanent exchange. This also guarantees that the actual needs of *LilyPond* users stays in the focus of development.


### Profile questions

#### Tagline
An 80 character eye-catcher.

Edit music scores with GNU LilyPond.

For information on the three description levels see https://developers.google.com/open-source/gsoc/help/org-profile#descriptions


#### Short Description
Max 180 characters

Frescobaldi is a text editor for working on LilyPond sheet music. It aims to be powerful, yet lightweight and easy to use. 


#### Long Description
Max 2000 characters. Explain why students should apply for a Frescobaldi project.

Frescobaldi is an IDE for editing musical scores, or rather input files to be used with the [GNU LilyPond](http://lilypond.org) notation software. While it tries to provide the most convenient and "graphical" user interface for working with scores it essentially sticks to its core responsibility of being a *text editor*.

Frescobaldi is written in Python 3 and PyQt5, which makes it very accessible for new contributors, the clean project architecture providing a comparably shallow learning curve. By engaging with Frescobaldi as a GSoC student you will also engage with the (user and developer) Communit yof GNU LilyPond, which is a very active and knowledgeable community.

### Technology Tags

* Python
* PyQt

#### Proposal Guidelines

"Guidance for students on how to apply to your organization. Should include any prerequisites or requirements. You may wish to include a template or tips for their proposals."

If you are interested in one of our suggested projects or if you have an idea for a project not listed on our [ideas page](https://github.com/wbsoft/frescobaldi/wiki/Google-Summer-of-Code) please contact us as early as possible, preferably through our [Forum/Mailing list](https://groups.google.com/forum/#!forum/frescobaldi). Mentor availability may change without notice, and so we may be forced to reject or ignore applications that are not discussed before.

We don't impose specific formal requirements on an application but we expect you to communicate clearly before submitting an application. Depending on the project your potential mentor or the community may ask you to provide samples of work or other means to demonstrate your ability, for example through discussing actual questions about coding approaches. If you are interested in a specific project please prepare ideas how you would approach the task and what concretely you would intend to implement within the GSoC project.

#### Proposal Tags

"Enter tags that students can select (one) from and apply to their own proposals to help organize them. Examples: New Feature, Optimization."

We should consider this while organizing the ideas list and then use the results for that list.

#### Contact

The Google Group is listed, do we have a "general email" to be used (optional)?

#### Links

I assume there are no Google+ or Twitter links for Frescobaldi?

I added http://lilypondblog.org/?s=frescobaldi as "Blog", is that appropriate?