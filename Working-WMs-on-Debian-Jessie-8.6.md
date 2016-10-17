Due to bug in Qt in versions between 5.2 and 5.5 App might not show tray icon in the tray bar \(issue details [#86](https://github.com/Nitrokey/nitrokey-app/issues/86)\).
Following is the list of WMs on Debian Jessie 8.6 where tray icon was shown, tested under Virtual Box 4.2.18:
- Cinammon
- LXDE
- KDE (our white icon is not quite visible on bright background)
- Mate (white icon on bright background)

Not working:
- XFCE (since it needs to be run as root)
- Gnome 3
- Classic Gnome

Not run at all:
- Gnome Wayland (not running under Virtual Box)
- Openbox

System was up to date. Test date 2016-10-17.
Used 0.5.1 version of the App. Package downloaded from main site: 
`https://www.nitrokey.com/files/app/nitrokey-app_0.5.1_Debian-8-Jessie_amd64.deb`.
Qt version installed:
```
$ apt-cache show qt5-default 
Package: qt5-default
Source: qtbase-opensource-src
Version: 5.3.2+dfsg-4+deb8u1
```
