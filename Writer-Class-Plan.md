This document can be expanded on; the plan is not complete.

# Common Writer Classes
```
File (a book) which contains:
	FileHeader (including book name, author id, genre, tags, etc)
	FileContent (everything the user writes and the formatting that goes with it)

TextCursor can help other code navigate/change FileContent. In the writer plugin, there will be gui code that manipulates a TextCursor.

Parser will parse an entire file string into a File object.

Formats will contain various formats that navigate a FileHeader and/or FileContent to export the book in whatever format is needed.
	CustomMarkdown produces plain text. This can be used in testing or to let users export a human-readable version of the book.
```