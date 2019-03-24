# Component Hierarchy

* Root
  * App
    * Nav Bar
    * Main
    * Footer

# Nav Bar
* Nav Bar
  * UserButtonsContainer
    * UserButtons

# Main Page
* Main Page
  * BooksIndexContainer
    * BooksIndex
      * BooksIndexItem

# Other Components
* `/login` For login
  * SessionForm
* `/signup` For signup
  * SignUpForm
* `/books`
  * CurrentUserBooksContainer
    * BooksIndex
      * BookIndexItem
* `/books/:bookId`
  * BookShowContainer
    * BookShowItem
* `/bookshelves/:bookshelfId`
  * BookshelfContainer
    * BooksIndex
      * BooksIndexItem
* `/bookshelves/`
  * BookshelvesIndexContainer
    * BookshelvesIndex
      * BookshelvesIndexItem



