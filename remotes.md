In the [README](https://github.com/sinewalker/dotfiles/blob/master/README.md) I mention some remotes, tracked in `remotes.txt`, that contain some background for my own exploration.  I also mention adding the remotes after cloning _dotfiles_ for the first time... bit here's another gotcha:

The `git:` protocol is READ-ONLY

So that means the initial clone from github, [performed by dotfiles](https://github.com/sinewalker/dotfiles/blob/master/bin/dotfiles#L355) is a READ-ONLY copy. You won't be able to make local changes and `push` them back.

To remedy:

```sh
git remote rm origin
git remote add origin git@github.com:sinewalker/dotfiles.git
git branch --set-upstream-to=origin/master master
# add changes
# optionally git pull ad merge
git push origin master
```
