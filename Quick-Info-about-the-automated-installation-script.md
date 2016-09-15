# Good day!

With your freshly installed Mac, you can run the automated installation script to install
the software you need for your every-day work @ 5Minds!

The software which is getting installed is listed below:

## CLI-Tools
* ack!
* Tree - A recursive dictionary searcher
* wget - The HTTP/FTP - command-line tool

## Development-Server-Setup
* ngix - A Proxy-Server for TCP/UDP Protocol
* dnsmasq - A lightweigt DHCP-Server

## Development-Tools
* git - Main source-code versioning tool
* git-flow - A collection of git extensions for high-level repository operations
* gitkraken - GUI Client for git
* sourcetree - GUI client for git
* hub - A comman-line-wrapper for git
* MacVim - A fantastic super-powerful texteditor you definitely want to use!
* reattach-to-user-namespace - An error-workaround for tmux
* tmux - A Terminal multiplexer which obviously needs an error-workaround
* zsh - An alternative Bash-Shell for MacOS
* highlight - A beautiful presentation program
* nvm - Is a version manager for node.js
* z - Expansion for the Bash-Shell
* markdown - A lightweight markup-language
* midnight-commander - A classical file-manager with the look-and-feel of the original Norton Commander
* vim - An improved version of the standard vi-editor 
* neovim - The one and only editor, people will use in the future
+ node - A runtime environment for node.js 

## Office Tools
* Microsoft Office - Nice try being an office solution

## Browsers
* Google Chrome - Browser made by Google
* Devtools for Chrome
* Mozilla Firefox - Browser made by Mozilla

## Virtualisation software
* Virtual Box - Virtualisation software made by Oracle
* Virtual Box Expansion Pack
* VMWare Fusion - Virtualisation solution made by VMWare

## Encryption
* GPGTools - Encrypting toolbox
* OpenSSH - Tool for encrypted SSH connection 

## Admin-Tools
* pgAdmin - PostgreSQL Toolsbox
Docker-Toolbox - Toolbox for Docker, the software containersation tool

## Productivity supporting tools
* Alfred - An advanced spotlight-search box for MacOS
* Pandoc - A Markup-Converter
* htop - A process manager for MacOS
* sphinx
* zsh-Completions - Additional scripts for zsh
* Caffeine - A smart little program to keep your Mac alive while you are absent
* Slack - Major office chat tool
* iterm - Replacement Bash Shell for MacOS



# Little jump onto Docker

Once, docker is installed, it is usable by the following commands:

**Create the docker-machine:**

    docker-machine create --driver "virtualbox" <myBoxName>

**Start the docker-machine:**

    docker-machine start <myBoxName>

**Command to allow the docker commands to be used in the terminal:**

    eval "$(docker-machine env <myBoxName>)"

**Example command of any command you can run:**

    docker-compose up

In order to be able to work, the following command must be either stored in the ./bash_profile or being typed in on every session-start:
    eval "$(docker-machine env myBoxName)"

