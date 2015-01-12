### Choose a theme
You can choose a theme within those availlable in this repository or by creating yours.

To use use it just source it in your `config.fish`
```sh
source $FLINE_PATH/themes/default.fish
```
You can change a specific color by overwritting the matching variable after sourcing your theme
```sh
source $FLINE_PATH/themes/default.fish
set FLINE_HOME_BG 26A
set FLINE_PWD_FG normal
```

### Customize your prompt
You can customize your prompt using the `FISH_PROMPT` variable
```sh
set FLINE_PROMPT STATUS PWD WRITE N ARROW
```
