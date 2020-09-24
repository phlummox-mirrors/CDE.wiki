
[CDE](https://pg.ucsd.edu/cde/manual/) is (or was) an open-source tool that automatically packages up the Code, Data, and Environment required to deploy and run your Linux programs on other machines without any installation or configuration.

Given some program on Linux - you run it with CDE (a bit like running a program with `strace`), it records all the files (libraries, other executables etc) that the run used, and packages them up for you so that this environment can be shifted to some other computer and will (given reasonably similar Linux kernels) run on that computer as well.

It's effectively a sort of "quick and dirty" packaging of (as the name implies) all the code, data and environment needed to run the program.

I didn't use it all that often, but when I did, it was immensely useful. Currently, the manual is still up at <https://pg.ucsd.edu/cde/manual/>, but it looks it has been unmaintained since 2013, and the author, [Philip Guo](https://pg.ucsd.edu), has taken down the GitHub repository for it. (I guess because people kept sending through emails etc. asking queries about it, and he [considers it now unmaintained](https://pg.ucsd.edu/index.html#faq).)

A quick Google for `github CDE "Code, Data, and Environment"` found a few forks of it, and the most up to date I could see was [Danny Chang's](https://github.com/dc951015/CDE). (There might be more up to date repositories though, I only looked at a handful.) So I took a fork of that, just in case I ever get the chance to update the tool to work on recent Linux kernels. I've [archived](http://web.archive.org/web/20200502180620/https://github.s3.amazonaws.com/downloads/pgbovine/CDE/cde_2011-08-15_32bit?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAISTNZFOVBIJMK3TQ%2F20200502%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20200502T180615Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=90075c55c48ef1757c3a7add696e63396bfe7cd32c4c6d3639a6f2ecc610119a) [copies](http://web.archive.org/web/20200502180620/https://github.s3.amazonaws.com/downloads/pgbovine/CDE/cde_2011-08-15_64bit?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAISTNZFOVBIJMK3TQ%2F20200502%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20200502T180615Z&X-Amz-Expires=300&X-Amz-SignedHeaders=host&X-Amz-Signature=633a245dbfd1d29cb40260ab213b0819c7f1d0baa065daeaed43b5223c4c8eb7) on the [Wayback machine](https://archive.org/web/), too.

<br/>

***Edited to add***: Huh, well I'll be ... it looks like `cde` is actually [included in quite recent Ubuntu distributions](https://packages.ubuntu.com/focal/cde). And the Ubuntu maintainers put up Philip Guo's homepage in the package description, which probably led to constant emails etc. since he stopped working on it *seven years ago*. Pretty shitty behaviour on the Ubuntu maintainers' part, and I now quite understand the terse notices on Guo's homepage saying that he won't provide copies of old code, documents etc if they're not currently on his academic webpage. Just because you release a tool does not obligate you to support it forever. \
&nbsp; I found out about the Ubuntu version due to a [Medium article by John Samuel](https://medium.com/swlh/self-contained-repositories-58e0d3c7e435) -- I had no idea `cde` had made it into any distros as a standard package.

<br/>

***Further edit***: The [Debian](https://tracker.debian.org/pkg/cde) version of the package.
