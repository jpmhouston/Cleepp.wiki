Having entered Mac Batch Clipboard’s *batch mode* and copied some clipboard
items, each collected item will then be shown in the menu:

[[https://github.com/jpmhouston/Cleepp/blob/forkmain/Designs/Cleepp/Replay%20items%20menu.png|alt=Replay Items Menu]]

The items remaining to paste are shows in the middle section of the Batch Clipboard menu.
The item at the top is the most recent copied, the item at the bottom,
badged with “replay from here” will be the one that is pasted next.

(macOS versions before 14.0 Sonoma had limited capability to add badged to
menu items. The item to be pasted next will simply be the one at the bottom
of the history.)

These menu items as also available when relevant:

- **Cancel Collecting / Replaying** will cancel *batch mode* and return the clipboard
to its normal behavior, as mentioned in [[Batch Clipboard Menu Items]].

- **Delete History Item** is available for use via its keyboard shortcut
COMMAND (⌘) + DELETE (⌫) when mousing over one of the clipboard items,
or having used arrow-keys to highlight it.

—

Previous: [[Batch Clipboard Menu Items]]\
Next: [[Expanded Batch Clipboard Menu]]