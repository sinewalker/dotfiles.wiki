# Unix configuration design notes

Notes for my exploration and changes to my fork of "Cowboy" Ben Alman's [dotfiles](https://github.com/cowboy/dotfiles).

In this wiki, I am using the term _Unix_ to refer to all the "unix-like" operating systems that this project supports. Currently supported _Unix_ environments are

 * Apple Macintosh _macOS_ / _OS X_ / _Darwin_
 * Ubuntu

Planned support (as of 2017-02-17)

  * openSUSE
  * Raspbian
  * RedHat 6 (_System V_ and `yum`)
  * RedHat 7+ (_systemd_ and `dnf`)

While each is a _Unix_, they all differ in the flavour of command-line utilities and how you install applications, even amoung the various _Linux_ operating systems.  The project aims to work on all of these.

TODO: As these notes expand, this page will likely become an overview and the details will be in sub-pages of the wiki.


## Cowboy dotfiles overview

To summarise [the README](https://github.com/sinewalker/dotfiles/README.md):

 * the _dotfiles_ repo contains personal preferences for the _Unix_ programs that I use and wish to keep synchronised across all the computers (real or virtual) that I have a `$USER` for.

 * The bones of _dotfiles_ is a Bash script called `dotfiles` which orchestrates

    * downloading the latest configurations from the _dotfiles_ master repo on github
    * placing configuration files ("dot files") into locations within `$HOME` (the _copy_ and _link_ steps)
    * initialising the environment by installing wanted software packages that use the configurations

* There are three intentions:

    1. keep configurations consistent between computers
    1. support the different _Unix_ systems that I frequently use
    1. from a standard installation base, expand the host operating system to include the software I consider to be most vital for a particular _Unix_ environment
    1. separate policy (my own preferences) from mechanism (the `dotfiles` script itself and supporting utility scripts and functions).

TODO: expand these

### `copy` step

### `link` step

### `init` step

### other directories

## Sinewalker changes 

Here I describe my changes to the `dotfiles` script.

### `.bashrc`

### linking

### initialisation

#### dotfile utility functions

#### OS/Distribution detection

#### macOS/OS X

## Personal preferences

Here I note anything particularly special about my preferences.