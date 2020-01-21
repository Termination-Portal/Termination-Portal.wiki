In 2019, the Termination and Complexity Competition will be affiliated with [Toolympics](https://tacas.info/toolympics.php), with results presented during [TACAS 2019](https://conf.researchr.org/track/etaps-2019/tacas-2019-papers), April 7, Prague.

The competition will be run on the [StarExec platform](http://www.starexec.org/), a few weeks/days before the presentation of results, at the discretion of the organizer, Akihisa Yamada.

Result
------

[Result](http://group-mmm.org/termination/competitions/Y2019/)

Dates
-----

-   Tool and Problem Submission: <s>March 15, 2019</s> March 16, 2019 (AoE)
-   Communication of Initial Results: March 22, 2019
-   Finalization of Results: March 31, 2019
-   Presentation: April 7, 2019

Competition Categories and Awards
---------------------------------

The competition contains several categories for termination and complexity from the areas of term rewriting (all categories with HO/FO-TRSs, with- or without strategies) and programming languages (Logic Programming, Haskell, Java, C, integer transition systems, ...)

Proposals for new categories are welcome and will be discussed in [the mailing list](Termtools "wikilink").

A category is only run at the competition if there are at least 2 participants and at least 40 examples for this category in the underlying termination problem data base.

Competition Procedure
---------------------

All participants in the same category will be run on the existing problems of this category. There might be modifications of the rules suggested by the organizer and decided by the SC.

The wall-clock timeout will be 300 seconds, and 4 cores will be available (if a tool wants to use concurrent execution). The tools will be started in their directory and obtain

-   the problem file name on the command line,
-   and extra info from environment variables, cf. [Termination Competition 2014 technical details](Termination_Competition_2014_technical_details "wikilink")

The tools are expected to give an answer (YES, NO, MAYBE) in the first line on stdout, followed by a proof in ASCII, HTML, or CPF format. Exceptions to these rules are the [certified](http://www.termination-portal.org/wiki/Termination_Competition_Certified_Categories_Competition) (see also the [CPF-website](http://cl-informatik.uibk.ac.at/software/cpf/)) and [complexity](http://cl-informatik.uibk.ac.at/users/georg/cbr/competition/) categories. See all existing [categories](http://www.termination-portal.org/wiki/Category:Categories) for more details.

For those problems where a correct answer is (partially) known, any contradictory answer will be penalized by -10 points. However, we will try to accept bugfixes if they are sufficiently in advance to the finalization of results.

For those categories devoted to prove only termination or non-termination, the score of a tool is the number of non-contradictory answers minus the given penalization (if any).

Committees
----------

Steering Committee

-   Jürgen Giesl, RWTH Aachen, Germany
-   Albert Rubio (chair), UPC Barcelona, Spain
-   Christian Sternagel, Universität Innsbruck, Austria
-   Johannes Waldmann, HTWK Leipzig, Germany
-   Akihisa Yamada, NII, Japan

Organizing Commmittee

-   Akihisa Yamada, NII, Japan

Registration
------------

Participants must be registered on Starexec (so you can upload and test your solver): enter your data at [StarExecRegistration](https://www.starexec.org/starexec/public/registration.jsp), indicating the competition categories where you plan to enter tools and problems, and then upload your contributions to [StarExec](http://www.starexec.org)

Then, please email the competition's organizer (A. Yamada) indicating which categories you want to participate and the startexec IDs of your account, your tool, and a configuration per category. Participants of the previous competition can just indicate so if they want to participate to the same categories.

We recommend to register early. After the deadline, access to [StarExec](http://www.starexec.org) might be restricted. We need time to prepare the competition, and other competitions may be running in parallel.

It is highly recommended that participants also subscribe to the [termtools](http://lists.lri.fr/mailman/listinfo/termtools) mailing list, because that is where announcements will be made, and where discussion takes place.

StarExec Information
--------------------

this refers to StarExec in general, and not to Termination in particular.

-   [user guide](https://wiki.uiowa.edu/display/stardev/User+Guide)
-   (new in 2019) [issue tracker](https://github.com/StarExec/StarExec/issues)
-   [announcements and discussion](https://www.tapatalk.com/groups/starexec/index.php) ([combined feed for recent messages](https://www.tapatalk.com/groups/starexec/app.php/feed))
-   (obsolete) [announcements and discussion](http://starexec.forumotion.com/) (discontinued, but contains some information that is still valid and not available elsewhere)

Technical Detail
----------------

The competition will be running on [StarExec](http://www.starexec.org/) - a cross-community solver (tool) execution and benchmark (problem) library service under joint development (since 2012) at the University of Iowa and the University of Miami.

Competition data will be presented via [starexec-master](https://github.com/AkihisaYamada/starexec-master) (a successor of [star-exec-presenter](https://github.com/stefanvonderkrone/star-exec-presenter) developed at HTWK Leipzig).

Technical details about the execution platform (as of 2014) can be found [here](http://www.termination-portal.org/wiki/Termination_Competition_2014_technical_details).

Contact
-------

To contact the steering committee of the termination competition, send an email to terminationcompetitionsc<at>lists.rwth-aachen.de.

The competition organizers can be reached at akihisayamada<at>nii.ac.jp.

Send new problems for the competition to akihisayamada<at>nii.ac.jp

Changes with respect to 2018
----------------------------

These lists reflect the discussion in the community, and in the steering committee. Items are preliminary, and not officially binding. Please do not edit this list (unless you're in the SC). Instead, send proposals to termtools or terminationcompetitionsc mailing list, or create a new wiki page and put a link here.