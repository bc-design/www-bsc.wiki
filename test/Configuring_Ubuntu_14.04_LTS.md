---
title: Configuring Ubuntu 14.04 LTS
permalink: /Configuring_Ubuntu_14.04_LTS/
---

Install
-------

Wipe the disk; use LVM

Configure the software update settings

update all; restart

Proprietary Software
--------------------

-   ubuntu-restricted-extras
-   [Google Chrome](http://www.google.com/chrome)
-   [Mendeley](http://www.mendeley.com/download-mendeley-desktop/ubuntu/instructions/)
-   [Kingsoft Office](http://wps-community.org/)

Additional Configuration
------------------------

Note that [the dconf configuration system is slowly but surely replacing the old gconf configuration system](http://askubuntu.com/questions/91403/when-to-use-gconf-vs-dconf); dconf-editor and gsettings edit dconf, while gconftool2 edits gconf. If your configuration scripts currently use gconftool2, be prepared for them to break as more software is ported over to the dconf system!

### Unity Tweak Tool

use this tool to configure the number of workspaces.

### remove workspace switcher

via [AskUbuntu:](http://askubuntu.com/questions/38789/how-do-i-add-and-remove-the-workspace-switcher-launcher-from-the-unity-launcher)

-   gsettings get com.canonical.Unity.Launcher favorites
-   gsettings set com.canonical.Unity.Launcher favorites "[...]"

### Display date in Y-M-D (ISO) format

-   gsettings set com.canonical.indicator.datetime custom-time-format '%Y.%m.%d %T'
-   gsettings set com.canonical.indicator.datetime time-format 'custom'

### Default folder view

-   gsettings set org.gnome.nautilus.preferences default-folder-viewer 'list-view' (alt: 'icon-view')
-   gsettings set org.gnome.nautilus.preferences default-sort-order 'name' (alt: 'atime','type','size')

### Create 'bin' and 'repo' folders

-   mkdir \~/bin && chmod -R u+x \~/bin

### Create hotkeys

-   mkdir \~/repo

### Generate an SSH key

yes '' | ssh-keygen -N ''

### Display hidden startup applications

sudo sed -i "s/NoDisplay=true/NoDisplay=false/g" /etc/xdg/autostart/\*.desktop

### Keyboard configuration

if your keyboard lacks media buttons, go to 'Sound and Media' and set 'volume up', 'volume down', and 'mute' to ctrl+alt+super+up, ctrl+alt+super+down, ctrl+alt+super+space respectively.

Recommended software
--------------------

you definitely need these:

    unity-tweak-tool pinta pdfmod alarm-clock-applet pidgin libreoffice libreoffice-nlpsolver guake stellarium filezilla chromium-browser arduino inkscape ssh sshfs nmap traceroute apt-file hardinfo gsmartcontrol clementine git vlc

and these are good for working with different filesystems:

    gparted gpart xfsprogs reiserfsprogs reiser4progs kpartx jfsutils hfsutils hfsprogs davfs2

if you do math stuff, you may like these too:

    ipython ipython-notebook ipython-doc python-matplotlib python-matplotlib-doc gimp gimp-data-extras gimp-flegita gimp-gutenprint gimp-plugin-registry

Stuff I used to install that I don't install anymore:

    dconf-tools k3d openclipart-libreoffice videolan-doc gedit-plugins deluge deluged deluge-web gnome-shell gnome-panel xsane

-   Add SSH key to inventory and GitHub
-   Clone in desired Git repos
-   Install [Sage Math](/Sage_Math "wikilink")
-   Set the monitor turnoff and lock times
-   Log into the Ubuntu Software Center with your Ubuntu One credentials
-   Log into Google Chrome with your Google credentials
-   Add startup applications
-   Log into Mendeley
-   Install Comsol
-   Organize launcher items
-   Create other user accounts

[Category:Linux](/Category:Linux "wikilink")
