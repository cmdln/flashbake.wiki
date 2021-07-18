-----------------------------------------DRAFT DOCUMENT------------------------------------

Flashbake welcomes experienced and novice developers to help out with the project. New contributors should start by checking out the [open Issues](https://github.com/cmdln/flashbake/issues) to find something appropriate for their skill level. 

Before starting to work on an issue please get in touch with the maintainers to have the issue assigned to you. The easiest way to get in touch is to comment on the issue you're interested in. Similarly, if you have an idea for a new feature that is not a plugin then please discuss your idea with the maintainers by opening an issue.  

As for plugins, Flashbake's plugin system  is open, and we encourage people to create plugins for Flashbake. If you'd like your plugin to be added to be packaged with Flashbake please discuss your plugin with the maintainers by opening an issue.

## How to run and test

The key with working on Flashbake, and any software really, is to change small bits of code at a time, verify that your changes work, commit your changes once you know they work, and then continue. Whether these small changes should be a single line or changes to one file are really up to you and the complexity of your task. Nevertheless, smaller changes are always better. 

Here is a basic workflow we recommend while working on Flashbake:

1. First, clone the repository with `git clone git@github.com:cmdln/flashbake.git`
2. Next, [install Flashbake following the  instructions in the wiki](https://github.com/cmdln/flashbake/wiki/Installation).
3. Create a test Flashbake folder on your system with a `.flashbake` configuration file and a hot file for Flashbake to use for commits. [See the wiki](https://github.com/cmdln/flashbake/wiki/Configuration) for details on configuration.
4. Navigate to your test folder and run flashbake in three ways: `flashbake -d -v .` then `flashbake -c .` and finally a full Flashbake run with `flashbake .` For details on what the flags do see the [Running page on the wiki](https://github.com/cmdln/flashbake/wiki/Running).
5. Next, create a new branch that describes whatever your task is such as `git checkout -b fix_indentation`
6. Make one small change at a time (or at the most one file at a time), and test that it works by reinstalling Flashbake from your new branch so that the new installation has the small number of changes.
7. If your change doesn't raise any errors, commit the change to your branch, and go to step 9. If you had errors go to step 8.
8. If your change raises an error, then read the last line of the error message. If you don't understand why you're getting this error, then copy the error and search for it via Google. This will inevitably lead to TONS of Stack Overflow answers. Find one that seems to apply to your situation and try to adapt it to fix your issue. Remember that Python failure messages are a cascade (one failure leads to another, leads to another). Almost always you only have to read the last line or last two or three lines to find the error. Once you've fixed the error, commit to your branch and move to step 9.
9. If your change doesn't raise an error, then follow the process from step 6 again, and make another change (or at the most change one file at a time). Then reinstall Flashbake again with your new changes, run Flashbake, if those next set of changes work, then commit, and keep going.

This process will ultimately save you time, and it's how we advise all developers on this project to work even with something as seemingly simple as changing a few print statements.

To sum up: Do small changes, test them, and once they work commit the changes to your branch, and then repeat that process until your task is complete.

## Expectations before submitting a pull request

If you've followed the guide above then by the end of the process you should know that your code works. Before you submit a pull request, please do one final test with all changes committed to be absolutely sure it works as expected. 

Once you've submitted your pull request don't be surprised (or offended) if one of the maintainers asks you if you've tested your changes. We always want to be sure before moving on to the next step. 

After a pull request is submitted, one of the maintainers will test your code again, and even if it works they may ask for changes for reasons of style, code readability, and so on. 

Once everything is sorted out and your pull request has been approved it will be merged into master. This may take a few days after approval so please be patient.  


