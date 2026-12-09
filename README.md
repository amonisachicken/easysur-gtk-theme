<h1 align="center"> EasySur GTK Theme </h1>

<p align="center">
  <a href="https://github.com/amonisachicken/easysur-gtk-theme/releases"><img src="https://img.shields.io/github/v/release/amonisachicken/easysur-gtk-theme?display_name=tag" alt="Release"/></a>
  <a href="https://github.com/amonisachicken/easysur-gtk-theme/blob/main/LICENSE"><img src="https://img.shields.io/github/license/amonisachicken/easysur-gtk-theme" alt="License"/></a>
</p>

<br>
<p align="center"> <b> A softer WhiteSur fork with a macOS 10.1x-style gray gradient titlebar </b> </p>
<br>

EasySur is a fork of [WhiteSur GTK Theme](https://github.com/vinceliuice/WhiteSur-gtk-theme).
It keeps WhiteSur's macOS-inspired layout, buttons and app support, but replaces the
flat, near-white Light titlebar with the gentle vertical gray gradient used by macOS
10.10–10.14 (Yosemite through Mojave). The change is deliberately restrained: the
content area stays bright and readable, while the titlebar no longer glares at you.

> 中文简介：EasySur 是 WhiteSur 的 fork，保留其 macOS 风格布局与窗口按钮，主要把
> 过白的 Light 标题栏改为 macOS 10.1x 风格的纵向灰色渐变，并修复了 Pantheon 下
> 系统设置 / Pantheon Tweaks 的窗口按钮显示问题。支持 GTK 3/4、Cinnamon、Metacity 等。

<p align="center">
  <img src="docs/whitesur-vs-easysur.png" alt="WhiteSur-Light versus EasySur-Light titlebar"/>
</p>

## What EasySur changes

| Area | WhiteSur Light | EasySur Light |
|:--|:--|:--|
| Titlebar | flat `#ffffff` | vertical gradient `#f4f4f4` → `#e6e6e6` → `#d9d9d9` |
| Titlebar text | `#575757` | darker `#3d3d3d` for contrast on gray |
| Titlebar border | ~`#e0e0e0` | `#b7b7b7`, a visible macOS-style lip |
| Backdrop titlebar | almost white | softer `#fafafa` → `#f1f1f1` → `#ececec` |
| Dark titlebar | flat `#373737` | subtle `#414141` → `#373737` → `#2e2e2e` |

The gradient is implemented in the SCSS sources (`src/sass/_colors.scss`), not patched
into generated CSS, so every variant and every screen size is built consistently.
The Granite `@titlebar_gradient_a/b` colors and the Metacity 3 gradient are wired to
the same palette.

### Pantheon window controls fix

Pantheon's **System Settings** and **Pantheon Tweaks** build their titlebars from
`Gtk.CenterBox` + `Gtk.WindowControls` instead of a `Gtk.HeaderBar`. WhiteSur only
styles `headerbar windowcontrols`, so those buttons fell back to Adwaita's white
buttons and became nearly invisible on the light titlebar. EasySur now styles
`windowcontrols` globally in GTK 4, while keeping the headerbar-specific rules intact,
so close/minimize/maximize all render as traffic lights in those windows too.

<p align="center">
  <img src="docs/pantheon-buttons-before-after.png" alt="Before and after: Pantheon window controls"/>
</p>

<p align="center">
  <img src="docs/pantheon-window-controls.png" alt="EasySur window controls in Pantheon System Settings"/>
</p>

## Desktop support

| Desktop | GTK apps | Window decorations | Status |
|:--|:--|:--|:--|
| **Pantheon** | GTK 3/4 | GTK headerbars + Gala | Supported; custom `Gtk.WindowControls` fixed |
| **MATE** | GTK 3 | Marco / Metacity theme | Supported and tested with Marco 1.29 |
| **Cinnamon** | GTK 3/4 | Muffin / Metacity theme | Supported; uses the same Metacity theme |
| **XFCE** | GTK 3 | XFWM4 (separate PNG assets) | Supported; gradient XFWM4 decorations live in the companion [EasySur XFCE Theme](https://github.com/amonisachicken/easysur-xfce-theme) |
| **GNOME** | GTK 3/4 | GTK headerbars | Inherited from WhiteSur; libadwaita apps need extra setup |

### MATE

```bash
gsettings set org.mate.interface gtk-theme 'EasySur-Light'
gsettings set org.mate.Marco.general theme 'EasySur-Light'
```

MATE's window frame comes from Marco, which reads the Metacity theme. EasySur ships
gradient definitions for both the Metacity 1 and Metacity 3 formats, so older and
newer Marco releases get the same gray titlebar.

<p align="center">
  <img src="docs/mate-caja.png" alt="EasySur in MATE Caja"/>
</p>

### Cinnamon

```bash
gsettings set org.cinnamon.desktop.interface gtk-theme 'EasySur-Light'
gsettings set org.cinnamon.desktop.wm.preferences theme 'EasySur-Light'
```

Cinnamon's Muffin window manager reads the same Metacity theme as MATE, so the
titlebar gradient and traffic-light buttons are shared. Cinnamon's panel and menu
keep their native layout; EasySur only supplies the GTK and window-frame styling.

### XFCE

XFCE decorates non-CSD windows with XFWM4, which uses its own PNG artwork rather
than the GTK/Metacity theme. This repository still carries upstream WhiteSur's
flat white XFWM4 images. For the EasySur gradient titlebar, panel contrast fixes
and xfce4-terminal palettes, use the companion XFCE port:

```bash
git clone https://github.com/amonisachicken/easysur-xfce-theme.git
cd easysur-xfce-theme
./install.sh -c light -c dark --apply
```

It installs `EasySur-Light` / `EasySur-Dark` with both GTK and XFWM4 parts, so a
single selection in XFCE Settings → Appearance and Window Manager covers both.

## Install EasySur

```bash
# Light + Dark, normal opacity, into the per-user theme directory
./install.sh -d "$HOME/.local/share/themes" -n EasySur -c light -c dark -o normal

# Or only the Light theme
./install.sh -d "$HOME/.local/share/themes" -n EasySur -c light -o normal
```

Then select **EasySur-Light** in your desktop's appearance settings. GTK 3 apps and
Pantheon/Gala, Cinnamon, XFCE (GTK part), MATE and Budgie pick it up directly. GTK 4
apps that use libadwaita ignore GTK themes by design; use WhiteSur's `-l` option or
the included `tweaks.sh` if you want to theme those separately.

### Install from a release

Download `EasySur-v1.2.0-themes.tar.xz` from the
[releases page](https://github.com/amonisachicken/easysur-gtk-theme/releases), then:

```bash
mkdir -p "$HOME/.local/share/themes"
tar -xJf EasySur-v1.2.0-themes.tar.xz -C "$HOME/.local/share/themes"
```

The archive contains the pre-built `EasySur-Light` and `EasySur-Dark` themes, so
`sassc` is only needed when building from source.

### Notes on scope

- This fork is based on upstream commit `d578265` and is distributed under the MIT
  license, the same license as WhiteSur. See `COPYING`.
- The XFWM4 window-decoration PNGs in this repository still use the upstream
  white assets. The EasySur gradient for XFWM4, plus the XFCE panel and terminal
  integration, lives in the companion
  [EasySur XFCE Theme](https://github.com/amonisachicken/easysur-xfce-theme)
  repository.
- EasySur does not ship icons or cursors, and its `index.theme` no longer forces
  an icon/cursor theme that may not be installed; pair it with WhiteSur's icon theme
  if you want the complete look.
- Upstream's installer and tweaks are kept intact, so all WhiteSur options still work.

## Donate to the original author

If you like my project, you can buy me a coffee, many thanks ❤️ !

| PayPal | WeChat | AliPay |
|:---:|:---:|:---:|
|[![paypal](https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/paypal.png?raw=true "paypal")](https://www.paypal.me/vinceliuice)| [![wechat](https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/wechat.png?raw=true  "wechat")](https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/wechat.jpg?raw=true)|[![alipay](https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/alipay.png?raw=true  "alipay")](https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/alipay.jpg?raw=true)|

# Installation is easy!
<details> <summary> Required dependencies <b>(click to open)</b> </summary>

### "Install from source" deps
- sassc
- libglib2.0-dev-bin     `ubuntu 20.04`
- libglib2.0-dev         `ubuntu 18.04` `debian 10.03` `linux mint 19`
- libxml2-utils          `ubuntu 18.04` `debian 10.03` `linux mint 19`
- glib2-devel            `Fedora` `Redhat`

### Misc deps
- imagemagick            `(optional for GDM theme tweak)`
- dialog                 `(optional for installation in dialog mode)`
- optipng                `(optional for asset rendering)`
- inkscape               `(optional for asset rendering)`

Don't worry, WhiteSur installer already provides all of those dependencies.
</details>

<details> <summary> Recommended GNOME Shell extensions <b>(click to open)</b> </summary>

- [user-themes](https://extensions.gnome.org/extension/19/user-themes/) to enable gnome-shell theme (and not just the application theme)
- [dash-to-dock](https://extensions.gnome.org/extension/307/dash-to-dock)
- [blur-my-shell](https://extensions.gnome.org/extension/3193/blur-my-shell)

</details>

## Quick install

### Installing from source

1. Run `git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git --depth=1`

2. Run `./install.sh` to install the default WhiteSur GTK theme pack.

### Uninstall

- uninstall Gtk themes: `./install.sh -r`
- uninstall GDM theme: `sudo ./tweaks.sh -g -r`
- uninstall Firefox theme: `./tweaks.sh -f -r`
- uninstall Flatpak Gtk themes: `./tweaks.sh -F -r`

## There's so many customizations you can do!
Usage:  `./install.sh [OPTIONS...]`

<details> <summary> Options <b>(click to open)</b> </summary>

```bash

OPTIONS:
  -d, --dest DIR
   Set destination directory. Default is '/home/[USER_NAME]/.themes'

  -n, --name NAME
   Set theme name. Default is 'EasySur'

  -o, --opacity [normal|solid]
   Set theme opacity variants. Repeatable. Default is all variants

  -c, --color [light|dark]
   Set theme color variants. Repeatable. Default is all variants

  -a, --alt [normal|alt|all]
   Set window control buttons variant. Repeatable. Default is 'normal'

  -t, --theme [default|blue|purple|pink|red|orange|yellow|green|grey|all]
   Set theme accent color. Repeatable. Default is BigSur-like theme

  -s, --scheme [standard|nord]
   Set theme colorscheme style. Repeatable. Default is 'standard'

  -m, --monterey 
   Set to MacOS Monterey style. 

  -N, --nautilus [stable|normal|mojave|glassy|right]
   Set Nautilus style. Default is BigSur-like style (stabled sidebar)

  -l, --libadwaita 
   Install theme into gtk4.0 config for libadwaita. Default is dark version

  -f, --fixed 
   Install fixed accent color version. Default is adaptive version

  -HD, --highdefinition 
   Set to High Definition size. Default is laptop size

  --shell, --gnomeshell 
   Tweaks for gnome-shell. Options:

     1. -i, -icon [apple|simple|gnome|ubuntu|tux|arch|manjaro|fedora|debian|void|opensuse|popos|mxlinux|zorin|budgie|gentoo]
     Set gnome-shell panel 'Activities' icon. Default is 'standard'

     2. -b, -background [default|blank|IMAGE_PATH]
     Set gnome-shell background image. Default is BigSur-like wallpaper

     3. -p, -panelopacity [default|30|45|60|75]
     Set gnome-shell panel transparency. Default is 15%

     4. -h, -panelheight [default|smaller|bigger]
     Set gnome-shell panel height size. Default is 32px

     5. -sf, -smallerfont 
     Set gnome-shell font size to smaller (10pt). Default is 11pt

     6. normal, -normal 
     Set gnome-shell show apps button style to normal. Default is BigSur

  --round, --roundedmaxwindow 
   Set maximized window to rounded. Default is square

  --black, --blackfont 
   Set panel font color to black. Default is white

  --darker, --darkercolor 
   Install darker 'WhiteSur' dark themes. 

  --dialog, --interactive 
   Run this installer interactively, with dialogs. 

  --silent-mode 
   Meant for developers: ignore any confirm prompt and params become more strict. 

  -r, --remove, -u, --uninstall 
   Remove all installed WhiteSur themes. 

  -h, --help 
   Show this help. 

```

</details>

## Fix for libadwaita (not perfect)

<details> <summary> Details <b>(click to open)</b> </summary>

  Since the release of `Gnome 43.0`, more and more built-in apps use `libadwaita` now, and libadwaita does not support custom themes, which means we cannot change the appearance of app using libadwaita through `gnome-tweaks` or `dconf-editor`. For users who love custom themes, it’s really sucks!

  Anyway if anybody who still want to custom themes we can only do this way:

  that is to use the `theme file` to overwrite the `gtk-4.0 configuration file`. The result is that only Fixed making all gtk4 apps use one theme and cannot be switched (even can not switch to dark mode) If you want to change a theme, you can only re-overwrite the `gtk-4.0 configuration file` with a new theme, I know this method is not perfect, But at the moment it is only possible to continue using themes for libadwaita's apps ...

</details>

Run this command to install `WhiteSur` into `gtk-4.0 configuration folder` ($HOME/.config/gtk-4.0)

```bash
./install.sh -l                # Default is the normal dark theme
./install.sh -l -c light       # install light theme for libadwaita
```

## <p align="center"> <b> Change theme color and accent </b> </p>
<p align="center"> <img src="https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/colors-themes.png"/> </p>

#### - Install theme accent
Parameter: `--theme` `-t` (repeatable)

Example:

```bash
./install.sh -t red            # install red theme accent only
./install.sh -t red -t green   # install red and green theme accents
./install.sh -t all            # install all available theme accents
```

## <p align="center"> <b> Change Nautilus style </b> </p>
<p align="center"> <img src="https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/nautilus.png"/> </p>

Parameter: `--nautilus` `-N`

Example: `./install.sh -N mojave`

## <p align="center"> <b> Explore more customization features! </b> </p>
You can run `./install.sh -h` to explore more customization features we have
like changing panel opacity, theme opacity (normal and solid variant), window
control button variant, etc.

# <p align="center"> <b> Let's tweak! </b> </p>
Usage:  `./tweaks.sh [OPTIONS...]`

<details> <summary> Options <b>(click to open)</b> </summary>

```bash

 Usage: ./tweaks.sh [OPTION] 
   
 Tweaks for GDM theme. options

  -g, --gdm    Without options default GDM theme will install... 

      1. -b, -background [default|blank|IMAGE_PATH]   Set GDM background image Default is BigSur-like wallpaper

      2. -nd, -nodarken    Don't darken 'WhiteSur' GDM theme background image 

      3. -nb, -noblur    Don't blur 'WhiteSur' GDM theme background image 

   
 Tweaks for firefox. options

  -f, --firefox         [(monterey|flat)|alt|(darker|adaptive)]   Without options default WhiteSur theme will install...   Options:

      1. monterey       [3+3|3+4|3+5|4+3|4+4|4+5|5+3|5+4|5+5]   Topbar buttons (not window control buttons) number: 'a+b'   a: left side buttons number, b: right side buttons number

      2. flat           Monterey alt version    Flat round tabs...

      3. alt            Alt windows button version    Alt windows button style like gtk theme

      4. darker         Darker Firefox theme version    Darker Firefox theme version

      5. nord           Nord Firefox colorscheme version    Nord Firefox colorscheme version

      6. adaptive       Adaptive color version   You need install adaptive-tab-bar-colour plugin first   https://addons.mozilla.org/firefox/addon/adaptive-tab-bar-colour/

      7. link           Install links for theme    Link source file to theme folder

  -e, --edit-firefox [(monterey|flat)|alt|(darker|adaptive)]
   Edit 'WhiteSur' theme for Firefox settings and also connect the theme to the current Firefox profiles. 

   
 Others. options

  -F, --flatpak Support options: [-o, -c, -t...]   Connect 'WhiteSur' theme to Flatpak Without options will only install default themes

      1.  -o, --opacity [normal|solid]   Set 'WhiteSur' flatpak theme opacity variants Default is 'normal'

      2.  -c, --color [Light|Dark]   Set 'WhiteSur' flatpak theme color variants Default is 'light'

      3.  -t, --theme [default|blue|purple|pink|red|orange|yellow|green|grey]   Set 'WhiteSur' flatpak theme accent color Default is 'blue'

      4.  -s, --scheme [standard|nord]   Set 'WhiteSur' flatpak theme colorscheme style Default is 'standard'

  -d, --dash-to-dock 
   Fixed Dash to Dock theme issue. 

  -r, --remove, --revert 
   Revert to the original themes, do the opposite things of install and connect. 

  --silent-mode 
   Meant for developers: ignore any confirm prompt and params become more strict. 

  -h, --help 
   Show this help. 

```

</details>

## There's more themes you can try!
### <p align="center"> <b> Install and edit Firefox theme </b> </p>

<p align="center"> <a href="src/other/firefox">
<img src="https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/firefox.svg"/>
</a> </p>

#### - [Install Firefox theme](src/other/firefox)
Parameter: `--firefox` `-f`

Example: `./tweaks.sh -f`

#### - Edit Firefox theme
Parameter: `--edit-firefox` `-e`

Example:

```bash
./tweaks.sh -e           # edit the installed Firefox theme
./tweaks.sh -f -r        # remove installed Firefox theme
./tweaks.sh -f monterey  # install Monterey Firefox theme
```

##

### <p align="center"> <b> Install and customize GDM theme </b> </p>
<p align="center"> <img src="https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/gdm.png"/> </p>

#### - Install GDM theme
Parameter: `--gdm` `-g` (requires to be run as root)

Example: `sudo ./tweaks.sh -g`

#### - Change the background
Parameter: `--background` `-b`

Example:

```bash
sudo ./tweaks.sh -g -b "my picture.jpg" # use the custom background
sudo ./tweaks.sh -g -b default          # use the default background
sudo ./tweaks.sh -g -b blank            # make it blank
```

#### - Don't darken the background
Parameter: `--nodarken` `-nd`

Example:

```bash
sudo ./tweaks.sh -g -nd                          # darken the default background
sudo ./tweaks.sh -g -nd -b "wallpapers/snow.jpg" # darken the custom background
```

#### - Don't blur the background
Parameter: `--noblur` `-nb`

Example:

```bash
sudo ./tweaks.sh -g -nb                           # don't blur the default background
sudo ./tweaks.sh -g -nb -b "wallpapers/rocks.jpg" # don't blur the custom background
```

#### - Do more GDM customizations
You can do [the similar customization features in `./install.sh`](#theres-so-many-customizations-you-can-do)
like changing theme color (dark and light variant) and accent, GNOME Shell
'Activities' icon, etc. related to GDM. Run `./tweaks.sh -h` to explore!

##

### <p align="center"> <b> Fix for Flatpak </b> </p>

#### 1. Run command to fix it

```sh
sudo flatpak override --filesystem=xdg-config/gtk-3.0 && sudo flatpak override --filesystem=xdg-config/gtk-4.0
```

If you use flatpak apps, you can run this to fix theme issue

#### 2. Connect WhiteSur theme to Flatpak (gtk 3.0) (Snap not support)

Parameter: `--flatpak` `-F`

Example: `./tweaks.sh -F`

## <p align="center"> <b> Other recommended stuff </b> </p>
### <p align="center"> <b> WhiteSur Icon Theme </b> </p>
<p align="center"> <a href="https://github.com/vinceliuice/WhiteSur-icon-theme">
  <img src="https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/icon-theme.png"/>
</a> </p>
<br>
<p align="center"> <a href="https://github.com/vinceliuice/WhiteSur-icon-theme">
  <img src="https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/download-button.svg"/>
</a> </p>
<br>

### <p align="center"> <b> WhiteSur Wallpapers </b> </p>
<p align="center"> <a href="https://github.com/vinceliuice/WhiteSur-wallpapers">
  <img class="image" src="https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/wallpaper.gif"/>
</a> </p>
<br>
<p align="center"> <a href="https://github.com/vinceliuice/WhiteSur-wallpapers">
  <img src="https://github.com/vinceliuice/WhiteSur-gtk-theme/blob/pictures/pictures/download-button.svg"/>
</a> </p>
<br>

## Technical details and getting involved
Please go read [CONTRIBUTING.md](.github/CONTRIBUTING.md) for more info
