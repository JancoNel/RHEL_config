# RHEL Desktop Backup

## Restore GNOME settings
dconf load / < gnome-settings.dconf

## Restore extensions
Copy `extensions/` to:
~/.local/share/gnome-shell/extensions

## Restore desktop launchers
Copy `applications/` to:
~/.local/share/applications

## Restore themes/icons
Copy to:
~/.themes
~/.icons
