There is currently ten segments availlable for you. In this part I will cover everyone of them, how they look, how to configure them and customize them.

Feel free to create more and make fishline a better tool for our favorite shell.

## ARROW ![arrow_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/arrow.png "ARROW Preview")
Defined as `FLSEG_ARROW` in _`segments/arrow.fish`_, this segment is just a simple arrow to point in the begenining of your writing zone.

You can add this to your prompt by adding `ARROW` to `FLINE_PROMPT`.

You can customize via two variables:
* `FLCLR_ARROW_FG`: specify the foreground color of the segment (must be  valid color)
* `FLCLR_ARROR_BG`: specify the background color of the segment (must be  valid color)

## CLOCK ![clock_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/clock.png "CLOCK Preview")
Defined as `FLSEG_CLOCK` in _`segments/clock.fish`_, this segment is just a simple clock.

You can add this to your prompt by adding `CLOCK` to `FLINE_PROMPT`.

You can customize via two variables:
* `FLCLR_CLOCK_FG`: specify the foreground color of the segment (must be  valid color)
* `FLCLR_CLOCK_BG`: specify the background color of the segment (must be  valid color)

## N
Defined as `FLSEG_N` in _`segments/n.fish`_, this segment is basically a cariage return that close the previous segment without opening a new one.

You can add this to your prompt by adding `N` to `FLINE_PROMPT`.

You can not customize this segment.

## PWD ![pwd_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/pwd.png "PWD Preview")
Defined as `FLSEG_PWD` in _`segments/clock.pwd`_, this segment is showing you your current working directory with previous folder shortened to 1 character as well as if your base directory is your `$HOME` or the root folder.

You can add this to your prompt by adding `PWD` to `FLINE_PROMPT`.

You can customize via four variables:
* `FLCLR_PWD_FG`: specify the foreground color of the second part of the segment (must be  valid color)
* `FLCLR_PWD_BG`: specify the background color of the second part of the segment (must be  valid color)
* `FLCLR_PWD_FG_HOME`: specify the foreground color of the home part of the segment (must be  valid color)
* `FLCLR_PWD_BG_HOME`: specify the background color of the home part of the segment (must be  valid color)

## GIT ![git_clean_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/git-clean.png "GIT Clean Preview") ![git_dirty_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/git-dirty.png "GIT Dirty Preview")
Defined as `FLSEG_GIT` in _`segments/git.pwd`_, this segment show the current status of your GIT repository. It only shows up when you are in a GIT repository.

It show you how many commit you are ahead, behind, as well as if you have change to commit, untracked files, ...

You can add this to your prompt by adding `GIT` to `FLINE_PROMPT`.

This segment will show you:
* `➦ commit`: if you are detached from HEAD
* ` branch`: if your workflow is clean
* ` branch X↑X↓`: if you have some commit ahead or behind upstream
* ` master ×`: if you have untracked files
* ` master +`: if you have unstaged files with no untracked files
* ` master •`: if all your current modifications have been staged

This segment consider your workflow clean if there's nothing to commit or stage and no untracked file.

You can customize via six variables:
* `FLCLR_GIT_FG_CLEAN`: specify the foreground color of the segment when your workflow is clean (must be  valid color)
* `FLCLR_GIT_BG_CLEAN`: specify the background color of the segment when your workflow is clean (must be  valid color)
* `FLCLR_GIT_FG_DIRTY`: specify the foreground color of the segment when your workflow is dirty (must be  valid color)
* `FLCLR_GIT_BG_DIRTY`: specify the background color of the segment when your workflow is dirty (must be  valid color)
* `FLCLR_GIT_FG_DETACHED`: specify the foreground color of the segment when your current commit is detached from HEAD
* `FLCLR_GIT_BG_DETACHED`: specify the background color of the segment when your current commit is detached from HEAD

## FULLPWD ![fullpwd_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/fullpwd.png "FULLPWD Preview") ![fullpwd2_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/fullpwd2.png "FULLPWD2 Preview")
Defined as `FLSEG_FULLPWD` in _`segments/fullpwd.fish`_, this is a simple PWD segment showing your current working folder and the full path before.

You can add this to your prompt by adding `FULLPWD` to `FLINE_PROMPT`.

You can customize via two variables:
* `FLCLR_FULLPWD_FG`: specify the foreground color of the segment (must be  valid color)
* `FLCLR_FULLPWD_BG`: specify the background color of the segment (must be  valid color)

## VFISH ![vfish_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/virtualfish.png "VFISH Preview")
Defined as `FLSEG_VFISH` in _`segments/vfish.fish`_, this segment shows up if you are currently working under a `virtualfish` environment, in this case it show you the name of the current virtual environment in the segment.

You can add this to your prompt by adding `VFISH` to `FLINE_PROMPT`.

You can customize via two variables:
* `FLCLR_VFISH_FG`: specify the foreground color of the segment (must be  valid color)
* `FLCLR_VFISH_BG`: specify the background color of the segment (must be  valid color)

## STATUS ![status_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/status.png "STATUS Preview")
Defined as `FLSEG_STATUS` in _`segments/status.fish`_, this segment shows up when the return code of the last command is greater than 0, in this case it will show it in the segment.

You can add this to your prompt by adding `STATUS` to `FLINE_PROMPT`.

You can customize via two variables:
* `FLCLR_STATUS_FG`: specify the foreground color of the segment (must be  valid color)
* `FLCLR_STATUS_BG`: specify the background color of the segment (must be  valid color)

## WRITE ![write_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/write.png "WRITE Preview")
Defined as `FLSEG_WRITE` in _`segments/write.fish`_, this specific segment will show a padlock when the current working directory is not writeable.

You can add this to your prompt by adding `WRITE` to `FLINE_PROMPT`.

You can customize via two variables:
* `FLCLR_WRITE_FG`: specify the foreground color of the segment (must be  valid color)
* `FLCLR_WRITE_BG`: specify the background color of the segment (must be  valid color)

## USERHOST ![userhost_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/userhost.png "USERHOST Preview")
Defined as `FLSEG_USERHOST` in _`segments/userhost.fish`_, this segment shows you you current user name and you hostname.

You can add this to your prompt by adding `USERHOST` to `FLINE_PROMPT`.

You can customize via two variables:
* `FLCLR_USERHOST_FG`: specify the foreground color of the segment (must be  valid color)
* `FLCLR_USERHOST_BG`: specify the background color of the segment (must be  valid color)