There is currently ten segments availlable for you. In this part I will cover everyone of them, how they look, how to configure them and customize them.

Feel free to create more and make fishline a better tool for our favorite shell.

## ARROW ![arrow_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/arrow.png "ARROW Preview")
Defined as `FLSEG_ARROW` in _`segments/arrow.fish`_, this segment is just a simple arrow to point in the begenining of your writing zone.

You can add this to your prompt by adding `ARROW` to `FLINE_PROMPT`.

You can customize via two variables:
* `FLCLR_ARROW_FG`: it specify the foreground color of the segment (must be  valid color)
* `FLCLR_ARROR_BG`: it specify the background color of the segment (must be  valid color)

## CLOCK ![clock_preview](https://raw.githubusercontent.com/0rax/fishline/screenshots/clock.png "CLOCK Preview")
Defined as `FLSEG_CLOCK` in _`segments/clock.fish`_, this segment is just a simple clock.

You can add this to your prompt by adding `CLOCK` to `FLINE_PROMPT`.

You can customize via two variables:
* `FLCLR_CLOCK_FG`: it specify the foreground color of the segment (must be  valid color)
* `FLCLR_CLOCK_BG`: it specify the background color of the segment (must be  valid color)

## N
Defined as `FLSEG_N` in _`segments/n.fish`_, this segment is basically a cariage return that close the previous segment without opening a new one.

You can add this to your prompt by adding `N` to `FLINE_PROMPT`.

You can not customize this segment.