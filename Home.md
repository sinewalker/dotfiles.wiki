# Unix configuration design notes

Notes for my exploration and changes to this fork of "[Cowboy](https://github.com/cowboy)" Ben Alman's [dotfiles](https://github.com/cowboy/dotfiles).

In this wiki, the term _Unix_ refers to all the "unix-like" operating systems that this project supports. Currently supported _Unix_ environments are:

 * Apple Macintosh _macOS_ / _OS X_ / 10.11 _El Capitan_ and newer
 * Ubuntu 14

Planned support (as of 2018-03-31):

  * openSUSE _LEAP_ 43 and newer, and Tumbleweed
  * Raspbian
  * RedHat 7+ (using _systemd_ and `dnf`)
  * RedHat 6 (using _System V_ and `yum`)
  * Microsoft Windows (_perhaps_ ... with either [Cygwin](https://www.cygwin.com/) or the [WSL](https://blogs.msdn.microsoft.com/wsl/), and package management with [Chocolatey](https://chocolatey.org/))

While each is a _Unix_, they all differ in the flavour of command-line utilities (BSD vs GNU) and how you install applications, even among the various _Linux_ operating systems.  The project aims to work for all of these.

