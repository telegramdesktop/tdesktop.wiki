Currently, there are multiple Linux-only environment variables:
* `TDESKTOP_DISABLE_TRAY_COUNTER` - disables badge counter on tray icon and transfers icon rendering completely to the panel side (if you're using [SNI](https://www.freedesktop.org/wiki/Specifications/StatusNotifierItem/StatusNotifierItem/)-based tray)
* `TDESKTOP_FORCE_PANEL_ICON` - forces usage of `telegram{,-attention,-mute}-panel` icons (works only for SNI-based trays, due to panel-side icon rendering), helpful if you're using official binary, since it can't determine current icon theme on anything but KDE (since Qt can read KDE configs)
* `TDESKTOP_USE_PORTAL` - enables usage of XDG Desktop Portal on official binary, gives possibility to use KDE dialogs. Similar to `GTK_USE_PORTAL` on Firefox. There is no sense in this option on distribution packages, since they can use your system dialogs out-of-the-box.
* `QT_QPA_PLATFORMTHEME`: Specify which dialogs (including file chooser) to use. Set to `gtk3`to use GTK dialogs.
* `TDESKTOP_DISABLE_GTK_INTEGRATION` - disable GTK integration (GTK clipboard, GTK file dialog, GTK icon theme), use the system platformtheme plugin.
* `TDESKTOP_I_KNOW_ABOUT_GTK_INCOMPATIBILITY` - enable the system platformtheme plugin with GTK integration. The app may crash if you don't know what you're doing.
* `TDESKTOP_DISABLE_DESKTOP_FILE_GENERATION` - disables generation of .desktop file, in case you wrote your custom file. If you want to package official binary, there is `-externalupdater` option, which implies this feature too.

You can add these variables into `~/.pam_environment` or `/etc/environment`. Keep in mind that they are read by pam rather than by shell, thus `export` is incorrect syntax.

Example:
```
TDESKTOP_DISABLE_TRAY_COUNTER=1
TDESKTOP_USE_PORTAL=1
SOME_VARIABLE_FOR_OTHER_SOFTWARE=foobar
```