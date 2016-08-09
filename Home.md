# Welcome to the jacoco-on-new-code wiki!

## What is this?
It can help you to get the code coverage on new code from jacoco html report.
Two pre-conditions:
1. Jacoco HTML report for your whole project.  P.S. it is html report, neither the .exec file nor the .xml file.
2. the diff.txt, it would point out what's your code changes.  Generally, it can be got by "git diff".

Then it can tell you the total line coverage on new code, Exactly, the added and updated code,
And the breakdown list of each added/updated files.
All results would be presented in a html page.

## Why have this?
1. There is a [diff-cover](https://github.com/Bachmann1234/diff-cover) can do similar thing. However, it doesn't support jacoco so far.
2. In my use case,  the jacoco xml report is huge,  > 100M. Actually, most of info in it is not related to new code.
So I try to get the coverage info from the HTML report.  Then speed to parse XML would be faster.
3. [diff-cover](https://github.com/Bachmann1234/diff-cover) use an embedded git tool to search diff of code.  but I would like control the diff myself.  I can use "git diff" with specific prams I wanna,  of even edit the diff.txt to delete the part of code I don't care.

## Usage example:
1. under your local git workspace, get the diff info by

###   cmd->   `git diff origin/targetbranch >  gitdiff.txt`
2. run your test cases with jacoco enabled, and make sure it generates the HTML report
3. run this python script

###   cmd->   `python jacoco-on-new-code.py <gitdiff.txt path> <jacoco HTML report path>`

## P.S.

1. It is not tested fully,  if you get any bugs, pls ping me.

## Thanks

Great thanks to [diff-cover](https://github.com/Bachmann1234/diff-cover),  and this tools leverages some code of diff-cover.

And welcome to new contributor,  thanks in advance.
   
