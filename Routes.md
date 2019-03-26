### Routes

## Frontend Routes
* `/` For the main page
* `/login` For login
* `/signup` For signup
* `/books` For showing current_user's books
* `/books/:bookId` For showing a book with a limited number of reviews and review form
* `/bookshelves/:bookshelfId` For showing a bookshelf and user association
* `/bookshelves/` For showing current_user's bookshelves

## Backend Routes
### Users
* `POST /api/users` For signup

### Session
* `GET /api/session`
* `POST /api/session` For login
* `DELETE /api/session` For logout

### Books
* `GET /api/books` For current_user's books
* `GET /api/books/:id` For a specific book with its reviews

### Bookshelves
* `GET /api/bookshelves/` For getting all of current_user's bookshelves
* `GET /api/bookshelves/:id` For getting one bookshelf with associated user and books
* `POST /api/bookshelves/` For creating a bookshelf
* `DELETE /api/bookshelves/:id` For deleting a bookshelf, excludes default bookshelves
* `PATCH /api/bookshelves/:id` For editing a bookshelf

### Reviews
* `GET /api/books/reviews/:id` For getting a review
* `POST /api/books/:book_id/reviews` For creating a review
* `DELETE /api/books/reviews/:id` For deleting a review
* `PATCH /api/books/:book_id/reviews/:id` For editing a review