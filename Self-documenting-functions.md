# Self documenting shell functions

This idea came from languages like Java and particularly Python and Emacs Lisp:  It should be possible to query the system to learn how to use functions, what arguments the expect and what they return.

To this end there are a few conventions used

## Coding conventions

 * Functions contain a local `$FUNCDESC` variable that desribes the function.
 * Only "interactive" functions that would be called from a command-line MUST have
 * See the [Coding Standards page](https://github.com/sinewalker/dotfiles/wiki/Coding-Standards) for details.


## The `$FUNCDESC` variable

 * Begins with a one-sentence description on a single line
 * Has any further explanation needed to use the function (focus on *what* and *why*, not *how*)

### Why a `$FUNCDESC` variable?

 * Inspired by Bash's `$FUNCNAME`
 * Shell comments are not tokenised, so printing the function definition with `type` would miss them.

## Function `usage`

There is a `usage` function [in dotfiles](https://github.com/sinewalker/dotfiles/blob/master/bin/dotfiles#L49) (self-documented) that can be used to show function usage with parameters.  Use that.

## `describe` Functions

There is a `describe` function [in dotfiles](https://github.com/sinewalker/dotfiles/blob/master/bin/dotfiles#L68) which will print the first line of any `$FUNCDESC` that the function contains.