Welcome to the gnome-shell-extension-touchpad-indicator wiki!

## What is Touchpad Indicator?
Touchpad Indicator is a minimalistic Touchpad management extension for the Gnome Shell.

## What does it?
Touchpad Indicator allows you to switch your Touchpad On or Off, if a Trackpoint exists it is also possible to switch it On or Off through the extension (Needs 'xinput' to detect and switch the trackpoint).

There's further the possibility to automatically switch On or Off the touchpad and/or trackpoint if a mouse is detected at startup or if a mouse is plugged or 
The automatc switch off is disabled by default.

If your touchpad use synclient the extension also use synclient to switch the touchpad On or Off and not the standard gsettings values of gnome-shell.

## Where can I change settings?
To choose your preferred option you could change the values below "Indicatorsettings".

## How can I install the extension
The easiest way is to install the extension from https://extensions.gnome.org

You can use this link: [https://extensions.gnome.org/extension/131/touchpad-indicator/](https://extensions.gnome.org/extension/131/touchpad-indicator/)

If you want the newest code you should pull the code from github.
Pull the code from repository and move it to
~/.local/share/gnome-shell/extensions/touchpad-indicator@orangeshirt

Finally restart the shell with Alt+F2 and 'r' or logout and in.