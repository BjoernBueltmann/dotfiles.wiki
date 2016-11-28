# The magic of using 'Homebrew' with 'Cask' and how to get 'NVM' to work properly

This blogpost is about using 'Homebrew' and 'Cask' for installing software via terminal or script and what additional work has to be done in order to get 'NVM' working in terminal application.

## Overview about 'Homebrew'

'Homebrew', or synonymously just 'brew' is basically a terminal command program to add (non-gui-programs) to your MacOS system.
Once it's installed, a software package can be installed with just a single line.
What is special about 'brew' is that it takes sources from git and compiles them dependent on your system and installs them afterwards.

## Using 'Homebrew'
### Installation

'Homebrew' does not come along with MacOS; it needs to be installed prior to using.
To do so, open up a terminal and enter the following command:

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

If not already installed, a window opens up, asking whether to install XCode - the terminal development tools.
At this point, I would propose to close the window and just press 'Return' on the keyboard to let the terminal application install the XCode development suite.

### Using

For using 'Homebrew', you just need to search for an application package:

    brew search xxxx

Once the package name is known, it can be installed with the command

    brew install xxxx
