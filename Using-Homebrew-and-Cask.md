# The magic of using 'Homebrew' with 'Cask' and how to get 'NVM' to work properly

This blogpost is about using 'Homebrew' and 'Cask' for installing software via terminal or script on MacOS X and what additional work has to be done in order to get 'NVM' working in terminal application.

## Overview about 'Homebrew'

'Homebrew', or synonymously just 'brew' is basically a terminal command program to add (non-gui-programs) to your MacOS system.
Once brew is installed, a software package can be installed with just a single command-line.
What is special about 'brew' is that it takes sources from git and compiles them dependent on your system and installs them afterwards.

## Using 'Homebrew'
### Installation

'Homebrew' does not come along with MacOS; it needs to be installed prior to using.
To do so, open up a terminal and enter the following command:

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

If not already installed, a window opens up, asking whether to install XCode - the terminal development tools.
At this point, I would propose to close the window and just press 'Return' on the keyboard to let the terminal application install XCode in the background.

![XCode](https://s28.postimg.org/qrkv0mgdp/Screen_Shot_2016_12_02_at_5_34_09_PM.png)

### Using

For using 'Homebrew', you just need to search for an application package:

    brew search xxxx

![Searching brew](https://s16.postimg.org/eloj7lml1/Screen_Shot_2016_12_02_at_5_38_16_PM.png)

Once the exact package name is known, it can be installed with the command

    brew install xxxx

![Installing vim](https://s22.postimg.org/uq31kk8td/Screen_Shot_2016_12_02_at_5_38_46_PM.png)

As you can see in the picture above, all dependencies for the package (vim, in this example) are installed alongside with the package (vim) itself.

### Additional treatment for NVM to work properly

In order to use NVM in the terminal, it may be mandatory to add NVM to the ~/bash_profile.
This is done by the following three commands:

    echo "export NVM_DIR=\"$HOME/.nvm\"" > ~/.bash_profile
    echo ". \"$(brew --prefix nvm)/nvm.sh\"" >> ~/.bash_profile
    source ~/.bash_profile

