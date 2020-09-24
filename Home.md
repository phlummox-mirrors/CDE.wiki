
[CDE](https://pg.ucsd.edu/cde/manual/) is (or was) an open-source tool that automatically packages up the Code, Data, and Environment required to deploy and run your Linux programs on other machines without any installation or configuration.

Given some program on Linux - you run it with CDE (a bit like running a program with `strace`), it records all the files (libraries, other executables etc) that the run used, and packages them up for you so that this environment can be shifted to some other computer and will (given reasonably similar Linux kernels) run on that computer as well.

It's effectively a sort of "quick and dirty" packaging of (as the name implies) all the code, data and environment needed to run the program.

I didn't use it all that often, but when I did, it was immensely useful. Currently, the manual is still up at <https://pg.ucsd.edu/cde/manual/>, but it looks it has been unmaintained since 2013, and the author, [Philip Guo](https://pg.ucsd.edu), has taken down the GitHub repository for it. (I guess because people kept sending through emails etc. asking queries about it, and he [considers it now unmaintained](https://pg.ucsd.edu/index.html#faq).)

A quick Google for `github CDE "Code, Data, and Environment"` found a few forks of it, and the most up to date I could see was [Danny Chang's](https://github.com/dc951015/CDE). (There might be more up to date repositories though, I only looked at a handful.) So I took a fork of that, just in case I ever get the chance to update the tool to work on recent Linux kernels.





