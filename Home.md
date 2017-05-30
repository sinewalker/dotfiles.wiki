# Unix configuration design notes

Notes for my exploration and changes to this fork of "[Cowboy](https://github.com/cowboy)" Ben Alman's [dotfiles](https://github.com/cowboy/dotfiles).

In this wiki, the term _Unix_ refers to all the "unix-like" operating systems that this project supports. Currently supported _Unix_ environments are:

 * Apple Macintosh _macOS_ / _OS X_ / 10.11 _El Capitan_ and newer
 * Ubuntu 14

Planned support (as of 2017-02-17):

  * openSUSE _LEAP_ 42 and newer
  * Raspbian
  * RedHat 7+ (using _systemd_ and `dnf`)
  * RedHat 6 (using _System V_ and `yum`)
  * Microsoft Windows (_perhaps_ ... with either [Cygwin](https://www.cygwin.com/) or the [WSL](https://blogs.msdn.microsoft.com/wsl/), and package management with [Chocolatey](https://chocolatey.org/))

While each is a _Unix_, they all differ in the flavour of command-line utilities (BSD vs GNU) and how you install applications, even among the various _Linux_ operating systems.  The project aims to work for all of these.

----
TODO: As these notes expand, this page will likely become an overview and the details will be in sub-pages of the wiki.
----

## Cowboy dotfiles overview

To summarise [the README](https://github.com/sinewalker/dotfiles/README.md):

* the _dotfiles_ project contains personal preferences for the _Unix_ programs that I use and wish to keep synchronised across all the computers (real or virtual) for which I have a `$USER`

* The bones of _dotfiles_ is a Bash script called `dotfiles` which orchestrates:

  * cloning and pulling the latest configurations from the _dotfiles_ [master repository on github](https://github.com/sinewalker/dotfiles)
  * placing configuration files ("dot files") into locations within `$HOME`, backing up whatever was there to begin (the _copy_ and _link_ steps)
  * initialising the environment by installing wanted software packages that use the configurations (the _init_ step)

* These are the intentions:

  1. keep configurations consistent between computers
  1. support the different _Unix_ systems that I frequently use
  1. from a standard installation base, expand the host operating system to include the software I consider to be most vital for a particular _Unix_ environment
  1. separate _policy_ (my own preferences) from _mechanism_ (the `dotfiles` bash script itself and supporting utility scripts and functions)

### `link` step

Files in `$DOTFILES/link/` are symbolically linked to `$HOME`.  Then if you edit files in `$HOME` or pull the _dotfiles_ repository; the effect is to keep the local system settings in sync with the repository.  Most configuration files tracked by _dotfiles_ should be of this sort, but private/sensitive files MUST NOT be linked (or you will leak the private details to your public GitHub repository).

### `copy` step

Files in `$DOTFILES/copy/` are copied to `$HOME` _verbatim_; they are **not** linked.  This means changes made in the `$HOME` copy are _not_ reflected within the `$DOTFILES` working copy and will _not_ be noticed by git.

Cowboy's intention is that this will prevent unintended committing of sensitive/private data to the public repository at GitHub.  Instead these files should be edited once copied.

My own opinion is that this step should be replaced by a mechanism to retrieve/sync private files (such as SSH configuration or keys) from/with a private storage.

### `init` step

`dotfiles` will install and/or initialise environments and software using the scripts in `$DOTFILES/init`.  They are processed in alphanumeric order so you can use this for precident/requirements resolution.  They are also optionally named with a target operating system so that `dotfiles` is able to automatically select appropriate initialisations for the present platform.

### other directories

#### backups

Any files that `dotfiles` would overwrite in the _link_ or _copy_ steps are copied here for safe keeping.

#### bin

Useful scripts and cross-platform binaries.  This is added to `$PATH`.

#### caches

Utility cache files (e.g. `dotfiles` selected initialisation scripts). Ignored by the _dotfiles_ project git configuration.

#### conf

Miscellaneous configuration used by other parts of _dotfiles_ (e.g. custom fonts).

#### source

Files sourced  by `$HOME/.bashrc` when the bash shell starts.  Good place for shell aliases and functions. The files are sourced in alphanumeric order to effect dependencies, and SHOULD be grouped by purpose.

#### test

_dotfiles_ test modules.

#### vendor

_dotfiles_ sub-modules are cloned here.


## Sinewalker dotfiles changes 

Here I describe my changes to the `dotfiles` script. My intention here is to keep `dotfiles` itself as generic as possible, so that suitable Pull Requests could be made to Cowboy's original. That is: only _mechanism_ enhancements are made, not _policy_.

***There are two exceptions***:

 * when cloning _dotfiles_ for the first time, I have updated the fall-back GitHub user name to be _sinewalker_ instead of _cowboy_:

```bash
  git clone --recursive git://github.com/${github_user:-sinewalker}/dotfiles.git $DOTFILES
```

 * I have updated the banner at the very start of `dotfiles`, that prints with a link to Ben Alman's web site if we are running without the "`source`" option. It retains this and his copyright notice, and add's my own

### `.bashrc`

 * added `lssrc` alias to list the files in `${DOTFILES}/source` which are picked up by the existing `src` alias

   The `src` alias has an optional parameter to specify a file to source, and my `lssrc` just lists what you can source, using the same globbing pattern that `src` does (so it only picks up `${DOTFILES}/source/*.sh`; any other files in there will be skipped). It lists them without the `.sh` extension to be clear about how you specify it to `src`.

 * added bash completion function for `src` which picks valid `source/*.sh` files formatted so that `src` can source them

### linking

_No changes yet_.  **But Note** -- I include `~/.config` in this project, but not everything that stores configuration in `$XDG_CONFIG_BASE` is being tracked by _dotfiles_. So the project's `.gitignore` explicitly _excludes all children_ of `link/.config/` _except_ for particular utilities (currently only Midnight Commander).

It means that when you first run `dotfiles` to clone and install the project, you will want to review the `backups` directory and copy/move other settings back into `~/.config`.

TODO:  This should be done for you by `dotfiles` when it replaces that folder. It's a special case though, so I'm still considering it.

### initialisation

#### OS/Distribution detection

 * added `is_`_distribution_ functions for detecting _Unix_ flavours that this project supports

 That is: `is_suse`, `is_redhat6`, `is_redhat7` and so on.

 Also I updated `is_ubuntu` to use `lsb_release -i` for detecting "buntu" in the Linux distribution, rather than rely on the content of `/etc/issue` which could be changed. This also matches all the *buntu Ubuntu flavours, *u*buntu, *ku*buntu, *edu*buntu and so on.

 * expanded `get_os` to use the additional `is_`_os_ functions

#### dotfile utility functions

 * added `is_exe` to test whether it's argument is an executable command (any kind: file, alias, function...). I use this quite a bit in my `source` files for detecting if a command is going to work

 * added `error` and `usage` functions for shell functions to use in reporting usage errors.  Based upon my "self-documetning shell functions" pattern to use `$FUNCDESC` variables, which is modeled off Emacs' use of docstrings.

##### planned enhancements

Eventually all functions in `dotfiles` will be updated to move their comment lines into `$FUNCDESC` so that `whence funcname` shows descriptive details.  Any functions or aliases founnd in `source/*` or `init/*` which are of global use will also be folded into `dotfiles`, and all non-trivial functions in the entire project will adopt this `$FUNCDESC` pattern.

Also all functions that are _implementation helpers_ will be renamed to start with _two underscores_, e.g. the prompt helpers `prompt_thing` will be renamed to `__prompt_thing` to indicate they are not meant for interactive use. They also may not have `$FUNCDESC` if they're trivial.


#### macOS/OS X

 * in `init/20_osx_homebrew.sh`; added `brew_install_special_recipe`, `brew_reinstall_special_recipe` and `brew_install_special_cask` `to install Homebrew recipies and casks with options (i.e. to allow turning on options that the recipe or cask leaves out by default)

 * in `init/30_osx_homebrew_recipies.sh`; a _policy_ change that is worth noting here:  I make a call to the existing `brew_tap_kegs` function from `init/20_osx_homebrew.sh` to tap kegs used by _recipes_, as was already done for the _casks_ in `init/30_osx_homebrew_casks.sh`

#### global inits 

 * added `init/50_python.sh` to initialise/install Python (with support for virtual environments and Anaconda also)
 * change `init/50_node.sh` and `init/50_ruby.sh` to store virtual environments under `$HOME/lib` rather than within `$DOTFILES`

Global inits must work on all supported platforms, or else be renamed to include the OS, like with homebrew.

## Personal preferences

Here I note anything particularly special about my preferences.