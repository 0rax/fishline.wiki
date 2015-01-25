Before installing fishline make sure you have a Powerline's compatible font installed and selected for your terminal. If you dont see [Fonts Installation section](https://powerline.readthedocs.org/en/latest/installation.html#fonts-installation) of the Powerline documentation.

Clone fishline where you want, for example here in `~/.config/fish/fishline`:
```sh
git clone https://github.com/0rax/fishline.git/ ~/.config/fish/fishline
```

Now set this path as your `FLINE_PATH` in your `config.fish` and source `fishline.fish`.
```sh
set FLINE_PATH $HOME/.config/fish/fishline
source $FLINE_PATH/fishline.fish
```

Now call the fishline function with your last status (`$status`) as first argument in your `fish_prompt` function
```sh
function fish_prompt
    fishline $status
end
```