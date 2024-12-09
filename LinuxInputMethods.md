# Adding Japanese Language Input to a bone dry i3 setup

## Difference between setxkbmap and loadkeys

`localectl` / `loadkeys` is the default keyboard layout used for the system, while `setxkbmap` overrides this for the current X.org session. `setxkbmap` allows more control and allows switching between the layouts.
For my case, using the "de_CH-latin1" layout (which defaults to "ch" for X11) is fine, as I do not want to have Japanese as my default.
Extensively running Neovim now probably leads toward switching to a US keyboard layout in the long run, but that's another story.

## Using setxkbmap

`setxkbmap jp` switches the keyboard layout

## For Kitty

export GLFW_IM_MODULE=ibus

## Known Issues

`setxkbmap` reset after switching the window in i3: removed /etc/vconsole.conf. Apparently, systemd added a new one, but with commented default. Having a commented default in that file seems to be fine.
