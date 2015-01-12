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

If you have some problems with special characters, clone Powerline fonts and install them
```sh
git clone https://github.com/powerline/fonts
cd fonts
./install.sh
```