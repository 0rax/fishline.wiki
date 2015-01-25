Please consider reading the [Naming Convetion](Naming Convention) before making a new segment or a new theme. It's here to make everything more readable and clear for everyone.

### Segment Creation
The creation of a segment is easy: it consist in a file placed in `segments/` that is named `segment_name.fish`.

In this file you have to create a function called `FLSEG_SEGMENT_NAME` with the segment name in UPPERCASE. Note that the `FLSEG_` prefix is mandatory to make you segment called by fishline.

This function will be the core of you segment, do what you want here, you might want to call `FLINT_CLOSE BG FG` to close the previous segment and open your with the right color.

To load you new segment inside your prompt, reload Fishline

### Theme Creation


### Fishline Events
Events are a special part of Fishline, and not something used a lot.
It consist in some event based function that set internals to optimize your segment.

In the example of the `FLEVENT_GIT` it is defined to watch change on the `PWD` variable and check if you are currently inside a git repository every time `PWD` is modified. It will then set `FLINT_GIT` accordingly. It optimize the `GIT` segment in a way that it will prevent computing when you are outside a git repository.

You can add you own event by creating a file inside the `events/` folder and declare it as follow:
```Fish
function FLEVENT_NAME --on-event ARG
	...
end

# You can call your event in the same file if it need to be done at fishline startup
FLEVENT_NAME 
```

### Fishline Internals
* `FLSYM_*`: represent all the Powerline glyphs/special characters used by the segments. (Fell free to add more if needed)
* `FLINE_PATH`: set by the user, it represent the path of the fishline instalation
* `FLINE_PROMPT`: represent all the segment present inside the user prompt
* `FLINT_CLOSE BG FG`: close the previous segment and open a new one with the color passed as argument
* `FLINT_BCOLOR`: used by `FLINT_CLOSE` to know the foreground color of the closing glyph of the segment
* `FLINT_STATUS`: last user called command return value
* `FLINT_RELOAD`: functions that reload fishlne entirely
* `FLINT_GIT`: return value of a `git ls-files` command (this variable is check upon `PWD` change)
* `FLCLR_*`: represent the color set by the theme or the user (during segment creation you might want to add colors for your segment inside `themes/default.fish`, this file is always loaded during fishline initialisation)