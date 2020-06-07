Each header is a design decision followed by the reasoning for it.

## Using labels instead of buttons (active controls)

Any active control (and any Button or TextBox) prevent us from detecting when the mouse clicks using various events.
UserInputService usually shows these events but calls them processed - and if there *is* an active control over top of our plugin, we want to respect the processed argument.

If we generally only use labels and handle the input ourselves, we can:

- simulate AutoButtonColor in all cases (including custom colours for hover while selected)
- ensure we receive all mouse click events (useful for knowing if the user has moved or clicked off of some open menu)

Consequences:

- We must ensure to activate the plugin with the exclusive mouse to ensure that clicks & drags do not end up affecting anything in the 3D world

## Clipboard; using labels instead of textboxes for book content

We need a custom clipboard: Since we aren't showing the raw formatting but rather the result of the formatting, Roblox gives us no way to let the user put formatted text onto their system clipboard.

For displaying formatted text we could:

- use textboxes
	- Con: these would mess with click detection
	- Con: we can't control the mouse cursor; it is forced to be a dark arrow by Roblox
	- Con: we would have to use shortcuts other than ctrl+x/c/v for cut/copy/paste, or else we wouldn't know when the user is trying to paste from the system clipboard instead of the custom one (and their clipboard text would be added to the textbox regardless)
- use labels
	- Con: we'll have to implement custom textbox behaviour
	- Pro: we have complete control over how things look (including mouse cursor)
	- Con: we'll have to implement "import text"/"export text" behaviour
		- Pro: this gives us a place to let the user specify whether the text is plain or formatted in some way (if we choose to support external formats)
		- This feature can be implemented via opening a temporary script and reading its source when it changes OR opening up a textbox and letting the user copy/paste from it and then clicking "Done"