Clone fishline where you want, for example here in `~/.config/fish/fishline`:
```sh
git clone https://github.com/0rax/fishline.git/ ~/.config/fish/fishline
```

Set in your `config.fish` this fishline path and source it.
```sh
set FLINE_PATH $HOME/.config/fish/fishline
source $FLINE_PATH/fishline.fish
```

Now call the fishline function with your last status ($status) as first argument in your `fish_prompt` function
```sh
function fish_prompt
    fishline $status
end
```