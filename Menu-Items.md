[[https://github.com/jpmhouston/Cleepp/blob/forkmain/Designs/Cleepp/Normal%20menu.png|alt=Normal Menu]]

- **About Batch Clipboard...** will open the about box for the app with links
for opening the homepage, it’s source code on GitHub,
for sending support email, and for opening the Intro window.

- **Start Batch** to start a set of copies. It will put the clipboard into *batch mode*.\
\
Richt-clicking the menu, or clicking the menu icon with <kbd>CONTROL (^)</kbd>
pressed does the same thing when the clipboard is in normal mode, starting *batch mode*.\
\
When already in *batch mode* this menu item will be replaced by
**Start Replaying Items** which will put the first item of the batch on the clipboard
(useful if you want to paste it using your frontmost app's menu commands instead of
the Batch Clipboard shortcut).

- **Cancel Batch** to exit *batch mode* and return to normal clipboard behavior.\
\
Richt-clicking the menu, or clicking the menu icon with <kbd>CONTROL (^)</kbd>
pressed does the same thing when the clipboard is in *batch mode*, returning to normal.

- **Copy & Collect** will enter *batch mode* mode” if it isn’t already,
and tell the frontmost application to perform a copy. The default shortcut
<kbd>CONTROL (^)</kbd> + <kbd>COMMAND (⌘)</kbd> + <kbd>C</kbd>
can be changed in the settings, see [[Settings]].

- **Paste & Advance** will tell the frontmost application to perform a paste
then advance the clipboard to the next item collected. If no more items are
collected then the clipboard will exit  *batch mode* and return
to its normal behavior. The default shortcut
<kbd>CONTROL (^)</kbd> + <kbd>COMMAND (⌘)</kbd> + <kbd>V</kbd>
can be changed in the settings.

- **Settings...** will open a settings window, see [[Settings]].
The shortcut for this menu item, <kbd>COMMAND (⌘)</kbd> + <kbd>,</kbd>
is not global and will only work when the Batch Clipboard menu is open.

- **Quit Batch Clipboard** will remove Batch Clipboard from the menu bar and stop it from monitoring
the clipboard.
The shortcut for this menu item, <kbd>COMMAND (⌘)</kbd> + <kbd>Q</kbd>
is not global and will only work when the Batch Clipboard menu is open.

—

Previous: [[Special Menu Icon Actions]]\
Next: [[Batch Mode Menu Items]]