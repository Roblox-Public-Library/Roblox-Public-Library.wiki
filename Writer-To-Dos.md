Add [your name] at the beginning of a todo if you're working on it.

Feel free to design any of the "features to be designed" and expand them into their own section with their own tasks.

# Features to be designed

- [ ] must be able to save/load from any ModuleScript in the Explorer
  - if the ModuleScript does not have the correct format, it should refuse to load it
  - it should warn before attempting to overwrite a script that it didn't load from
- [ ] Allow anyone to paste into a fresh Script that the plugin opens for you. Once you change its source, the Script is deleted and the contents are saved onto a virtual clipboard that you can then paste into your story anywhere you like. You can customize it somehow so that the writer can interpret the clipboard as raw text or as Markdown format.
- [ ] Allow exporting the story into a Script in raw text and/or Markdown formats.

# Writer

The common code between the plugin and reader.

- [ ] [chess123mate starting on tests] TextCursor
- [ ] FileContent
- [ ] File

## Parsing

Note: each of the following must be a different function

Given a book's table (from a ModuleScript)...

- [ ] Parse the header of the .Text to get the format version
- [ ] Parse the rest of the header to get the page break list
- [ ] Take in the list of page breaks and compile all the chapters into a list of tables with:
>
    .ChapterName:string or nil if using chapter numbering
    .ChapterNum:chapter number or nil if this chapter is named
    .Index:1-based-index of where to start reading in .Text to see the chapter signifier

- [ ] Get past a page break or chapter signifier (return the index after they end)
- [ ] Parse the text at a given starting index up until the next page break.
  - Parsing should return a list of elements.
  - These elements must have a common interface that can be used by both the reader and writer scripts.


# Writer Plugin Assets

- [ ] Left & Right align (we already have middle)
- [ ] Header button
- [ ] Cut/Copy/Paste (these will use a custom clipboard since we can't access the user's system clipboard)
- [ ] New Chapter button (might just be text rather than a graphic)
- [ ] New book/Load/Save As buttons

# Writer Plugin

- [x] See if we can automatically maximize a plugin widget instead of opening in Roblox's viewport. We can then decorate the sides with various toolbars and navigation.
  - Result: we can make a floating widget (the user can expand it manually), but we can't receive input events through UserInputService, meaning we can't know when they press navigation keys or shortcuts.
- [x] See if we can mimic keyboard input through UserInputService to create a fake TextBox
  - Result: With a lot of work we could mimic a standard US keyboard (ignoring alt keys, like how alt+1 produces ☺), but we can't support other languages. ex, by switching to a French Canadian layout, pressing `/` produces `é`, but through the UserInputService we can choose between KeyCode.Slash or (with `GetStringForKeyCode`) `É` - there's no general way to determine which symbol is supposed to be entered.
- [ ] Must be able to type text and commands into textboxes
  - [ ] Support selecting text across multiple text boxes
  - [ ] Overriding the ctrl+c/v commands, at least partially (if someone copies something in the plugin and then pastes it, there's what's on our custom clipboard (if anything) vs what's on the user's system clipboard (which is pasted in whether we want it or not)
  - [ ] Intercept commands like ctrl+b (some commands may enter undesirable text that must be deleted)
- [ ] When the plugin is closed, set the camera back to where it was when plugin was opened (since wasd controls are not disabled)
- [ ] or look into using ContextActionService and see if we can prevent the camera from being moved without preventing input to the plugin
- [ ] Deselect the selection when the plugin is opened and maybe restore it when closed

## Features

- [ ] new book: creates a ModuleScript with the required content for an empty book; should put the ModuleScript as a child of whatever was selected, if anything; user should be told that ModuleScript can be moved around
- [ ] load book: use what is selected; prompt if nothing selected or what is selected is not a valid book
- [ ] save book as: select what to save the book as (confirm if user tries to overwrite an existing ModuleScript); default can be what it was opened from (if anything)
- [ ] get text boxes working so if the user types...<br>
  words {ctrl b}text{ctrl b} and so on<br>
	... then "text" will be bolded
- [ ] bold/italics
- [ ] cut/copy/paste (custom clipboard)
- [ ] support importing/exporting from other sources
- [ ] underlining
- [ ] selecting 1+ lines of text even if they contain different formatting
- [ ] images
- [ ] editing images after they're in place
- [ ] page breaks (ctrl+enter) [or maybe these aren't necessary when there are chapters?]
- [ ] chapters
- [ ] alignment of paragraphs and images
- [ ] When user loads a book, an "Automatically Save Changes" checkbox should be available in whatever screen comes up to choose which book to load 
- [ ] If not automatically saving changes, "new book" or "load book", if unsaved changes to a currently open book, should ask what to do with them first
- [ ] "save book as" option (with menu and confirm overwrite)

# Reader

- [ ] UI must be designed

# Stress Tests

These tests can be run for every piece of the writer, when enough features have been implemented. ex, we can test that large books can be stored in memory by the Writer code, displayed in the Reader code, and edited in the Plugin code.

- [ ] Test books with 100k+ characters without page breaks (even all in one sentence)
  - If this is a problem, introduce mandatory breaking
  - ex, maybe after 5k characters (or whatever we decide), a page break is added at the start of the next paragraph (or the start of the next sentence if no paragraphs, and if no sentences are coming up, just cut it off at any word or (as a last resort) anywhere)
- [ ] Test a chapter where every character uses different font, color, bold, etc in a reader with text size at minimum and book resolution at maximum
  - In particular, client-side memory & performance for having that many TextLabels on screen at once
  - If this is a problem, limit # of changes (so that not every character can be different for multiple paragraphs)