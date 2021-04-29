Currently, there are multiple Linux-only environment variables:
* `TDESKTOP_USE_GTK_FILE_DIALOG` - use GTK file dialog (portal dialogs take precedence over this). This is not recommended, it is better to install `xdg-desktop-portal` and `xdg-desktop-portal-gtk` from your distro repos.
* `DESKTOP_APP_DISABLE_GTK_INTEGRATION` - disable GTK integration (GTK clipboard, GTK file dialog, GTK icon theme), use the system platformtheme plugin.
* `DESKTOP_APP_I_KNOW_ABOUT_GTK_INCOMPATIBILITY` - enable the system platformtheme plugin with GTK integration. The app may crash if you don't know what you're doing.
* `DESKTOPINTEGRATION` - disables generation of .desktop file, in case you wrote your custom file. If you want to package official binary, it is better to create `/etc/tdesktop/externalupdater` with the path to binary.

You can add these variables into `~/.pam_environment` or `/etc/environment`. Keep in mind that they are read by pam rather than by shell, thus `export` is incorrect syntax.

Example:
```
TDESKTOP_USE_GTK_FILE_DIALOG=1
DESKTOP_APP_I_KNOW_ABOUT_GTK_INCOMPATIBILITY=1
SOME_VARIABLE_FOR_OTHER_SOFTWARE=foobar
```