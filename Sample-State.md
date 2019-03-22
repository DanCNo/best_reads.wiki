# Sample State
js```


***





{
  entities: {
    users: {
      1: {
        id: 1,
        username: "pageturnerismyrealname",
        bookshelf_ids: ["1", "2", "3", "8"]
      },
      2: {
        id: 2,
        username: "judgeabookbycover",
        bookshelf_ids: ["4", "5", "6", "7"]
      }
    },
    books: {
      1: {
        id: 1,
        title: "The Count of Monte Cristo",
        description: "A man is wrongfully imprisoned, escapes from jail, acquires a fortune and takes revenge",
        author: "Alexandre Dumas",
        pages: 1488,
        published_date: "1844",
        review_ids: [1,4,5,8]
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "I couldn't put it down. Literally. I spilled some superglue and...",
        user_id: 1,
        book_id: 1,
        rating: 5
      }
    },
    bookshelves: {
      1: {
        id: 1,
        user_id: 1
        title: "have read"
        book_ids: [1, 5, 9, 20]
      },
      2: {
        id: 2,
        user_id: 1
        title: "Books about spaceships"
        book_ids: [2,5,7,3]
      },
    },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
```