Adding a book into the library

- Copy/paste model into ServerStorage.Books
- The book management plugin can observe the new book and give it an ID. When you click "Generate Book", the plugin creates a new book model that links to the most recently added book, creating the model from a template in ServerStorage (perhaps ServerStorage.BookModelTemplate) and placing it at the location of the last selected object in the workspace, and then it should automatically select the new book.
- Management plugin will add id, name, author, and any other information needed by the client into the workspace book model.