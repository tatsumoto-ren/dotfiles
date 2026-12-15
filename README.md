# Dotfiles for everybody

> https://tatsumoto.neocities.org/

Configuration files and scripts that I use on my computer.

![screenshot](https://user-images.githubusercontent.com/69171671/151655369-699b6e83-e0ef-47e0-986e-be786717c917.png)

## Programs used

* Distro
  - [Arch Linux](https://archlinux.org/)
* Shell
  - zsh
  - [zsh-theme-powerlevel10k](https://archlinux.org/packages/community/x86_64/zsh-theme-powerlevel10k/)
* Terminal:
  - [Kitty](https://wiki.archlinux.org/title/Kitty).
  - I like [rxvt-unicode](https://wiki.archlinux.org/title/Rxvt-unicode),
    but for some reason, it still doesn't support Unicode and emojis,
    so I have to rely on something else for the time being.
* Preview images in terminal:
  - Kitty supports image previews without ueberzug.
    You only need to modify your LF config slightly.
  - Other terminals:
    - [ueberzug](https://archlinux.org/packages/?name=ueberzug)
    - [ueberzugpp](https://github.com/jstkdng/ueberzugpp)
    - Ubuntu: [ueberzug](https://packages.ubuntu.com/noble/ueberzug)
* Fonts:
  - [Hack Nerd Font Mono](https://archlinux.org/packages/extra/any/ttf-hack-nerd/)
  - [FontAwesome](https://archlinux.org/packages/extra/any/awesome-terminal-fonts/)
  - `fonts-noto`:
    [Ubuntu](https://launchpad.net/ubuntu/+source/fonts-noto),
    [Arch](https://archlinux.org/packages/extra/any/noto-fonts/)
* WM:
  - [i3-wm](https://archlinux.org/packages/community/x86_64/i3-wm/).
    It's probably one of the few decent WMs.
    No gaps, no animations, no transparency, no blur, no rounded borders, no shadows,
    and no unnecessary visual clutter.
* Multi-monitor:
  - [autorandr](https://github.com/phillipberndt/autorandr) + [libinput-tools](https://archlinux.org/packages/?q=libinput-tools)
  - [xrandr](https://wiki.archlinux.org/title/Xrandr)
  - [arandr](https://archlinux.org/packages/?name=arandr)
* Status bar
  - [i3blocks](https://archlinux.org/packages/community/x86_64/i3blocks/)
  - [nm-applet](https://manpages.ubuntu.com/manpages/noble/man1/nm-applet.1.html)
* Launcher
  - [rofi](https://archlinux.org/packages/community/x86_64/rofi/)
* File Manager
  - [lf](https://github.com/gokcehan/lf)
  ([Tutorial](https://github.com/gokcehan/lf/wiki/Tutorial))
* Fuzzy finder
  - [fzf](https://wiki.archlinux.org/title/Fzf)
* Image viewer and manga reader
  - [nsxiv](https://wiki.archlinux.org/title/Sxiv)
    - Press `Ctrl-x` then `x` to copy the image, `y` for its filename, or `Y` for its full path.
    - Press `Ctrl-x` then `c` or `m` to copy or move marked files. Existing files are skipped and reported.
* Volume:
  - [pulsemixer](https://archlinux.org/packages/extra/any/pulsemixer/)
  - [pamixer](https://archlinux.org/packages/extra/x86_64/pamixer/)
  - [pavucontrol](https://archlinux.org/packages/extra/x86_64/pavucontrol/)
* X utils
  - [hsetroot](https://archlinux.org/packages/extra/x86_64/hsetroot/)
  - [xwallpaper](https://archlinux.org/packages/extra/x86_64/xwallpaper/)
  - [xdotool](https://archlinux.org/packages/extra/x86_64/xdotool/)
  - [xbacklight](https://archlinux.org/packages/extra/x86_64/xorg-xbacklight/)
  - [xss-lock](https://wiki.archlinux.org/title/Session_lock#xss-lock)
* brightness
  - brightnessctl.
    To use without sudo,
    add yourself to the video group: `sudo usermod -a -G video $USER`
* Manga OCR
  - [Lancet](https://github.com/Ajatt-Tools/lancet)
* Video player
  - [mpv](https://wiki.archlinux.org/title/Mpv)
  - [mpv scripts](https://github.com/search?q=topic%3Ampv+org%3AAjatt-Tools+fork%3Atrue&type=repositories)
* Renaming files
  - [vidir](https://aur.archlinux.org/packages/vidir)
  - A custom command in LF's config.
* Music
  - [mpd](https://wiki.archlinux.org/title/Music_Player_Daemon)
  - [ncmpcpp](https://wiki.archlinux.org/title/Ncmpcpp)
  - mpc
* Passive immersion
  - [impd](https://github.com/Ajatt-Tools/impd)
* RSS reader
  - [newsboat](https://wiki.archlinux.org/title/Newsboat)
* Archives
  - atool
* System monitor
  - [btop](https://archlinux.org/packages/extra/x86_64/btop/)
* [Various scripts](#shell-scripts) in [~/.local/bin/](.local/bin)
* Handy
  - [aliases](.config/shell/aliasrc)
  - [functions](.config/shell/functionrc)

## Installation

I assume you're using a distro based on Arch Linux.
If not, I can't guarantee that all the scripts and configs will work.
You can still fork this repository and adjust them as needed, if necessary.

Run the following commands in order:

```
git clone --depth 1 --recurse-submodules "https://github.com/tatsumoto-ren/dotfiles.git" ~/dots
cp -rfT ~/dots ~/
cp -rf ~/.git ~/.config/dotfiles
rm -rf -- ~/dots ~/.git
echo '*' >> ~/.config/dotfiles/info/exclude
```

Then relogin.

## Usage

Use the [dot](.config/shell/aliasrc#L56) command to manage your dotfiles.
For example, `dot status` or `dot add <file>`.
For more information, see
[Tracking dotfiles with Git](https://wiki.archlinux.org/title/Dotfiles#Tracking_dotfiles_directly_with_Git).

## Shell scripts

### Desktop and system

- [`cabl`](.local/bin/i3cmds/cabl) - Search the web or create an Anki card from selected or copied text.
- [`dropdowncalc`](.local/bin/i3cmds/dropdowncalc) - Open a drop-down calculator in i3.
- [`dmenuunicode`](.local/bin/dmenuunicode) - Search for an emoji or symbol and copy it or type it directly.
- [`dmenurecord`](.local/bin/dmenurecord) - Record your screen, webcam, or audio.
- [`maimpick`](.local/bin/maimpick) - Take a screenshot of the whole screen, a window, or a selected area.
- [`sysact`](.local/bin/sysact) - Lock the screen, suspend, hibernate, reboot, or shut down.
- [`displayselect`](.local/bin/displayselect) - Choose a display, mirror screens, or arrange monitors.
- [`setbg`](.local/bin/setbg) - Set a wallpaper from a file or pick one at random from a directory.

### Audio and video

- [`lmc`](.local/bin/lmc) - Adjust volume and screen brightness or mute the speakers or microphone.
- [`pauseallmpv`](.local/bin/pauseallmpv) - Pause all running mpv players at once.
- [`trympv`](.local/bin/trympv) - Play a link in mpv or open it in your browser if playback fails.

### Files and documents

- [`lfub`](.local/bin/lfub) - Launch lf with image previews.
- [`lf-file-op`](.local/bin/lf-file-op) - Copy an image, filename, absolute path, or file URI to the clipboard.
- [`lf-select`](.local/bin/lf-select) - Mark images in nsxiv or sxiv to select them in lf.
- [`linkhandler`](.local/bin/linkhandler) - Open a link in the appropriate application for its content.
- [`compiler`](.local/bin/compiler) - Compile a document based on its file extension.
- [`opout`](.local/bin/opout) - Open the compiled output of a document, including PDFs in build directories.

### Status bar

- [`sb-music`](.local/bin/statusbar/sb-music) - Show the current MPD track. Right-click to pause or scroll to change tracks.
- [`sb-cpu_usage`](.local/bin/statusbar/sb-cpu_usage) - Show CPU usage. Click to see the busiest processes.
- [`sb-cpu_freq`](.local/bin/statusbar/sb-cpu_freq) - Show the average CPU frequency in GHz.
- [`sb-memory`](.local/bin/statusbar/sb-memory) - Show RAM or swap usage.
- [`sb-disk`](.local/bin/statusbar/sb-disk) - Show available disk space for a mount point.
- [`sb-nettraf`](.local/bin/statusbar/sb-nettraf) - Show data sent and received since the last update.
- [`sb-pulsevol`](.local/bin/statusbar/sb-pulsevol) - Show speaker or microphone volume.
- [`sb-popupgrade`](.local/bin/statusbar/sb-popupgrade) - Upgrade installed packages in a terminal.

## Credits

Certain config files, parts of files and scripts are based on
[voidrice](https://github.com/LukeSmithxyz/voidrice).
