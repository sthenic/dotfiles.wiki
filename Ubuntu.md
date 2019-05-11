# Introduction

This guide is written for Ubuntu 17.10

# Ubuntu Settings

## Dock

* Auto-hide the Dock: **On**

## Privacy

* Purge Trash & Temporary Files: **Every 14 days**

## Power

* Blank Screen: **Never**

## Keyboard Shortcuts

*Settings > Keyboard > Shortcuts*

* Set `Alt+Tab` as shortcut to `Switch Applications` not `Switch Windows`.

# Assorted Applications

    sudo apt install unrar gparted

# Firefox

1. Install flash plugin, VLC and ffmpeg to get H.264 codecs

        sudo apt install flashplugin-installer vlc ffmpeg

2. Install [add-ons](https://addons.mozilla.org/en-US/firefox)

   * uBlock Origin
   * NoScript Secutury Suite
   * Privacy Badger

3. Configure the browser

    * Don't send information to Mozilla.
    * Disable smooth scrolling.

# Gnome

## Installation

1. Install Gnome tweaking tool

        sudo apt install gnome-tweak-tool

2. Install Gnome's *User Themes* extension through the *Ubuntu Software*  application. (Possibly included in the Gnome tweaking tool.)

3. Install the No Tofu fonts

        sudo apt install fonts-noto-hinted

3. Install the Arc theme

        sudo apt install arc-theme

4. Git clone icon repos and install by moving the root directories to `~/.icons`

        git clone https://github.com/horst3180/arc-icon-theme.git
        git clone https://github.com/rudrab/Shadow.git

5. Git clone the Thunderbird Arc theme and follow installation instructions

        git clone https://github.com/JD342/arc-thunderbird-integration.git

## Configuration

Modify `~/.icons/Arc/index.theme` to point to the `Shadow` icon set as fallback.

    Inherits=Shadow,gnome

Open the Gnome tweaking tool and perfom the remaining configuration.

### Extensions

Activate the **User themes** extension.

### Appearance

* Animations: **On**
* Applications: **Arc-Darker**
* Cursor: **DMZ-White**
* Icons: **Arc**
* Shell: **Arc**

### Desktop

* Mounted volumes: **Off**

### Fonts

* Window Title: **Noto Sans Regular 11**
* Interface: **Noto Sans Regular 11**
* Document: **Sans Regular 11**
* Monospace: **Noto Mono Regular 11**

### Top Bar

* Application Menu: **On**
* Clock > Date: **On**
* Calendar > Week Numbers: **On**

# Graphics

Install latest stable graphics drivers through Ubuntu's *Software & Updates*.

# Music

    sudo snap install spotify

# VPN

1. Install OpenVPN network manager for Gnome

        sudo apt install network-manager-openvpn-gnome

2. Download VPN configuration files and certificates from Banhof.

3. Configure VPN **from file** in *Settings > Network > VPN*.

# Terminal

* Size: `120x35`
* Transparency: **On**
* Terminal bell: **Off**
