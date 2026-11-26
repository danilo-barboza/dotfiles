# Boostrap

Congrats on setting up your new mac! Just try to execute the following commands:

```
git clone git@github.com:danilo-barboza/dotfiles.git ~/dotfiles
cd ~/dotfiles
./bootstrap
```

This also applies:
* `./macos-settings`: key repeat, Caps Lock → Control for the keyboards
  connected at the time, system shortcuts. Re-run it after connecting a new keyboard.
* `./app-settings`: Rectangle settings, Ghostty config (linked from `ghostty/config`).

Then it offers to log out, which key repeat needs.

Cool, the basic is configured. Now install the apps:

```
./install-apps.sh
```

# TODO
* Automatically install Solarized Dark theme in iTerm2 (https://github.com/altercation/solarized/tree/master/iterm2-colors-solarized)
