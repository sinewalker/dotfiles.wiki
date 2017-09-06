This started out as issue [#24](https://github.com/sinewalker/dotfiles/issues/24) but even when that issue is (eventually) Closed, these notes will be important to maintain/improve coding:

----

## Naming conventions

Functions and variables should have the following naming conventions applied consistently in *dotfiles*

 * **bash-completion** functions begin with one underscore (e.g. `_command` completes for `command`)
 * **private functions** and variables begin with two underscores (e.g. `__prompt_git`). 
 * **variable names** *SHOULD* be `UPPERCASE`
 * use `underscores_for_spaces` in names, not minus-signs or KhamalCase
 * group **utility functions** (not intended to be called interactively) by a namespace (e.g. `__prompt`)
 * ***don't* use Microsoft style** is-a naming (e.g. `fn_SomeFunction`, `STR_SOME_VARIABLE`)

## Shell coding standards

 * in functions, use `local` variables in preference to "private" global ones, if possible
 * **always wrap variable references**:  `${SOME_VARIABLE}`
 * **always quote expansions**: `"${@}"`, `"${arr[@]}"`, `"${*}"`
 * ***usually* quote/wrap parameters**: `"{$1}"` (fixes spaces in param values)
 * use `--long-switch-names` for commands (e.g. GNU utilities), when they are available
 * only **interactive functions** need and should have `$FUNCDESC` (see [#23](https://github.com/sinewalker/dotfiles/issues/23))

## What's an "interactive" function, or a private function? 

 Interactive functions (and aliases) are intended to be called by someone from a command prompt or as part of some throw-away script.  Private functions (and aliases) are to keep the code DRY or be a building-block for *dotfiles* itself, and are not generally useful otherwise. 

There *are* cases where a building-block function also has interactive utility (e.g. `path_add`/`path_remove`, `is_osx` *etc*).  Whether we should have a "private" `__path_add` and a public `path_add` alias for it is debatable.

## Other general style/programming tips

 * [Defensive Bash Programming](http://www.kfirlavi.com/blog/2012/11/14/defensive-bash-programming/)
 * [Bash-hackers:/syntax/Parameter Expansion](http://wiki.bash-hackers.org/syntax/pe)
 * [Bash-hackers wiki](http://wiki.bash-hackers.org/start) (general tips/howto)